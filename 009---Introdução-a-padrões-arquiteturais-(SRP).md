Neste momento, nosso `app/server.rb` está com muitas responsabilidades. Ao passo que adicionarmos mais regras de negócio, modificarmos mecanismos de persistência ou de manipulação de mensagens, este código sofrerá modificações por diversos motivos, sendo um potencial foco para bugs e problemas na aplicação. 

Um princípio muito comum no design de arquitetura de software é o _Princípio da Responsabilidade única_, do inglês [Single responsibility Principle](https://en.wikipedia.org/wiki/Single-responsibility_principle), ou "SRP", que traz como premissa básica que todo componente de software deve ter uma responsabilidade única, apenas _1 motivo para modificação_. No nosso caso, claramente nosso server terá diversos motivos para modificação, violando assim este importante princípio. 

Vamos então analisar quais responsabilidades nosso server tem no momento e como podemos fazer para transferir estas responsabilidades a componentes menores:

1) Manipulação de sockets
2) Processamento de pedidos: roteamento de mensagens
3) Controle da lógica: executar a ação correta
4) Ação no modelo de negócio (regra de negócio): leitura e persistência dos emails
5) Construção da resposta: representação do resultado do controle da operação

Sendo um servidor, podemos deixar a lógica de _manipulação de sockets_ sendo sua resonsabilidade, entretanto as outras responsabilidades podem ser transferidas a outros componentes. Começando pelo _processamento de pedidos_, a seguinte lógica de processamento do _client request_ pode ser refatorada para um método à parte:
```
...
first_line = client.gets                                    
puts first_line                                             
                                                            
second_line = client.gets                                   
puts second_line                                            
                                                            
if first_line == "GUARDAR email\n"                          
  email = second_line.chomp                                 
                                                            
  save_to_db(email)                                         
                                                            
  response = "CRIADO\nEmail <#{email}> guardado com sucesso"
  client.puts response                                      
elsif first_line == "GET email\n"                           
  email = second_line.chomp                                 
                                                            
  if exist_in_db?(email)                                    
    response = "OK\n#{email}"                               
  else                                                      
    response = "NotFound\n"                                 
  end                                                       
                                                            
  client.puts response                                      
end                                                                                                                  
...
```
Criamos um método chamado `process_request(client)`, que recebe o _client_ como argumento e lá colocamos toda está lógica. Com uma ligeira modificação, este método não deverá enviar a _resposta para o client_, mas será responsável por _processar o request_ e retornar a _string de resposta_ que será enviada ao client pelo código principal.
```
...
def process_request(client)                        
  first_line = client.gets                         
  puts first_line                                  
                                                   
  second_line = client.gets                        
  puts second_line                                 
                                                   
  if first_line == "GUARDAR email\n"               
    email = second_line.chomp                      
                                                   
    save_to_db(email)                              
                                                   
    "CRIADO\nEmail <#{email}> guardado com sucesso"
  elsif first_line == "GET email\n"                
    email = second_line.chomp                      
                                                   
    if exist_in_db?(email)                         
      "OK\n#{email}"                               
    else                                           
      "NotFound"                                   
    end                                            
  end                                              
end                                                
                                                   
loop do                                            
  client = socket.accept                           
  response = process_request(client)               
                                                   
  client.puts(response)                            
                                                   
  client.close                                     
end                                                
                                                   
socket.close                                       
```
O código principal - que está dentro do loop - , e que trata de manipular o socket, agora ficou muito menor e com uma única responsabilidade: _manipular sockets_. Podemos melhorar ainda mais nosso server, refatorando o `process_request(client)` para outra classe. Começamos por criar nosso teste:

`app/request_processor_test.rb`
```
require 'test/unit'                                                            
require_relative '../../app/request_processor'                                 
                                                                               
class RequestProcessorTest < Test::Unit::TestCase                              
                                                                               
  def test_process_request                                                     
    request  = "GUARDAR email\ntest@acme.com"                                  
    response = RequestProcessor.process(request)                               
                                                                               
    assert_equal "CRIADO\nEmail <test@acme.com> guardado com sucesso", response
  end                                                                          
```
Atenção aqui que, estamos nos preocupando apenas com a _responsabilidade_ do nosso componente, que é receber uma `string` já lida pelo socket (isto é funcão do `server.rb`), processá-la e devolver uma resposta. 

Rodamos o teste `ruby test/app/request_processor_test.rb` e o mesmo falha, pelo que a classe ainda não existe. Então implementamos a classe bem como o _método de classe_ `process`:

`app/request_processor.rb`
```
class RequestProcessor                                 
  def self.process(request)                            
    lines = request.split("\n")                        
    first_line, second_line = lines.values_at(0, 1)    
    puts first_line                                    
    puts second_line                                   
                                                       
    if first_line == "GUARDAR email"                   
      email = second_line.chomp                        
                                                       
      save_to_db(email)                                
                                                       
      "CRIADO\nEmail <#{email}> guardado com sucesso"  
    elsif first_line == "GET email"                    
      email = second_line.chomp                        
                                                       
      exist_in_db?(email) ? "OK\n#{email}" : "NotFound"
    end                                                
  end                                                  
                                                       
  private                                              
                                                       
  def self.save_to_db(email)                           
    File.write('./db/emails.txt', email)               
  end                                                  
                                                       
  def self.exist_in_db?(email)                         
    content = File.read('./db/emails.txt')             
    emails = content.split("\n")                       
                                                       
    emails.include?(email)                             
  end                                                  
end                                                    
```
Agora já temos o teste verdinho :D

Como boa prática de testes, sempre que um teste passa, convém rodarmos os outros testes. Ao correr `ruby test/app/server_test.rb`, o server termina com o seguinte erro:
```
app/server.rb:17:in `block in <main>': undefined method `process_request' for main:Object (NoMethodError)
```
Como era esperado, fizemos o refactoring mas nos esquecemos de modificar o server de forma que passe a utilizar o `RequestProcessor`:
```
require 'socket'                                  
require './app/request_processor'                 
                                                  
socket = TCPServer.new(4242)                      
                                                  
puts 'Listening to the port 4242'                 
                                                  
loop do                                           
  # Waits for a new connection                    
  client = socket.accept                          
                                                  
  # Reads the client request                      
  request = ""                                    
  while line = client.gets                        
    break if line == "\n"                         
    request += line                               
  end                                             
                                                  
  # Processes the request which returns a response
  response = RequestProcessor.process(request)    
                                                  
  # Sends the response to the client              
  client.puts(response)                           
                                                  
  # Closes the client connection                  
  client.close                                    
end                                               
                                                  
socket.close                                      
```
Todos testes passam!

## Conclusão
Nesta sessão vimos como aplicar o princípio da responsabilidade única no nosso servidor, deixando assim o código relacionado à manipulação de sockets isolado. Com isto, acabamos por naturalmente criar um componente à parte, que trata apenas de _processar o request_.

Na próxima sessão, vamos continuar este refactoring arquitetural de modo a criar um componente responsável pelo "controle da lógica".
 
