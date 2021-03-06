Neste momento [nosso arquivo de testes](https://github.com/leandronsp/yata/wiki/006---Testando-nosso-servidor) está com alguma duplicação e lógica desnecessária:
```
def test_save_email                          
  server = TCPSocket.open('localhost', 4242) 
...
def test_get_email                          
  server = TCPSocket.open('localhost', 4242)

...
def read_response(server) 
  response = ''           
                          
  while line = server.gets
    response += line      
  end                     
                          
  response                
end
```
Podemos utilizar um método disponível na lib TestCase, chamado `setup`, que será executado sempre _antes de cada teste_:
```
def setup
  @server = TCPSocket.open('localhost', 4242)
end
```
E, dentro de cada teste, podemos remover as linhas que fazem conexão com o server, pois esta responsabilidade será do método `setup`. E por ser um método separado, a variável server passará a ser _de instância_:

```
def test_save_email
  @server.puts ...
  ...
end
...
```
A linha que _fecha a conexão_ com o server também pode ser removida, pois podemos delegar a um método do `TestCase` chamado `teardown`, que é executado ao fim de cada teste:
```
def teardown
  @server.close
end
```
Nossos testes agora ficam muito mais limpos:
```
class ServerTest < Test::Unit::TestCase                                          
  def setup                                                                      
    @server = TCPSocket.open('localhost', 4242)                                  
  end                                                                            
                                                                                 
  def teardown                                                                   
    @server.close                                                                
  end                                                                            
                                                                                 
  def test_save_email                                                            
    @server.puts "GUARDAR email\ntest@acme.com"                                  
    response = read_response(@server)                                            
                                                                                 
    assert_equal "CRIADO\nEmail <test@acme.com> guardado com sucesso\n", response
  end                                                                            
                                                                                 
  def test_get_email                                                             
    @server.puts "GET email\ntest@acme.com"                                      
    response = read_response(@server)                                            
                                                                                 
    assert_equal "OK\ntest@acme.com\n", response                                 
  end                                                                            
                                                                                 
  def read_response(server)                                                      
    response = ''                                                                
                                                                                 
    while line = @server.gets                                                    
      response += line                                                           
    end                                                                          
                                                                                 
    response                                                                     
  end                                                                            
end                                                                                                                                                            
```
Como o `setup`, `teardown` e `read_response` tratam de algo muito específico com a responsabilidade de conectar ao server e ler uma resposta qualquer, uma boa abordagem seria colocá-los [num módulo à parte](https://medium.com/@lucaspenzeymoog/uses-for-modules-in-ruby-mixins-and-namespaces-efab56575d84), por exemplo num `helper`. 

`test/test_helper.rb`
```
require 'socket'                               
                                               
module TestHelper 
  attr_reader :server
        
  # É chamado antes de cada teste                     
  def setup                                    
    @server = TCPSocket.open('localhost', 4242)
  end                                          

  # É chamado ao fim de cada teste                                               
  def teardown                                 
    @server.close                              
  end                                          
                                               
  def response                                 
    acc = ''                                   
                                               
    while line = @server.gets                  
      acc += line                              
    end                                        
                                               
    acc                                        
  end                                          
end                                            
```
Agora, este helper, por ser um módulo, pode ser incluído na classe de teste:

`test/app/server_test.rb`
```
...
require_relative '../test_helper'

class ServerTest < Test::Unit::TestCase
  include TestHelper
  ...
```
Com isto, o código da classe fica ainda mais limpo, focando apenas no teste da regra de negócio, que é enviar mensagens para o servidor:
```
require 'test/unit'                                                              
require 'socket'                                                                 
require_relative '../test_helper'                                                
                                                                                 
class ServerTest < Test::Unit::TestCase                                          
  include TestHelper                                                             
                                                                                 
  def test_save_email                                                            
    server.puts "GUARDAR email\ntest@acme.com"                                  
                                                                                 
    assert_equal "CRIADO\nEmail <test@acme.com> guardado com sucesso\n", response
  end                                                                            
                                                                                 
  def test_get_email                                                             
    server.puts "GET email\ntest@acme.com"                                      
                                                                                 
    assert_equal "OK\ntest@acme.com\n", response                                 
  end                                                                            
end                                                                              
```

