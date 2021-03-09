Neste momento, nosso TCP server consegue atender a um formato de mensagem muito específico, criado por nós:
```
GUARDAR email\n
test@example.com

GET email\n
test@example.com
```
E responde também em um formato específico:
```
CRIADO\n
Email <test@example.com> guardado com sucesso
```
Entretanto, como podemos representar novos tipos de mensagens? E se quiseremos pedir mais informações no _request_? Para informações que tem alguma relação, como por exemplo `pets de um determinado user`, como isto poderia ser representado?

Poderíamos continuar melhorando nosso formato, mas à medida que mais pessoas que desenvolvem fossem trabalhar no código do nosso servidor, estas mesmas teriam de aprender o formato criado por nós, o que seria improdutivo. 

Não precisamos reinventar a roda, já existe um protocolo chamado "Hypertext Transfer Protocol", ou [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol).

## Mensagens no formato HTTP
O protocolo HTTP define um conjunto de regras de formato para a mensagem, o que caracteriza a _especificação_ HTTP. Para que nosso servidor saiba responder a pedidos HTTP, temos de obedecer ao formato, caso contrário, clientes HTTP como um _navegador web_ não conseguirão processar a resposta adequadamente. 

Um request HTTP simples pode ser definido da seguinte forma:
```
GET /who_are_you HTTP/1.1\r\n\r\n
```
Ao que a reposta:
```
HTTP/1.1 200\r\n\r\nI am the server!\n
```
O padrão comum de uma resposta HTTP é:
```
HTTP/1.1 <status-code>\r\n<response-headers>\r\n<response-body>\n
```
Com isto, podemos começar por escrever um teste que faz um pedido HTTP ao servidor, ao que este responde _também_ no formato HTTP:

`test/e2e/server_test.rb`
```
def test_get_hello_http                               
  server.puts "GET /hello HTTP/1.1\r\n\r\n"           
                                                      
  assert_equal "HTTP/1.1 200\r\n\r\nHello\n", response
end                                                   
```
Para fazemos o teste passar, adicionamos no `RequestProcessor` o seguinte bloco de código:
```
...
elsif first_line.match(/.*?HTTP.*?/)  
  ### HTTP ####                       
  verb, path, _, = first_line.split   
                                      
  if verb == 'GET' && path == '/hello'
    controller = HelloController.new  <----- Chama o controller responsável por executar a ação e estruturar a resposta
    controller.show                   
  end                                 
end                                   
...
```
Controller:
```
require './app/views/hello_view_model'
                                      
class HelloController                 
  def show                            
    HelloViewModel.render_show        
  end                                 
end                                   
```
E, por fim, a nossa View:
```
class HelloViewModel           
  def self.render_show         
    "HTTP/1.1 200\r\n\r\nHello"
  end                          
end                            
```
All tests passed!

### Subindo o server em development
Para testarmos nosso servidor com um cliente HTTP de verdade, vamos primeiro subir o servidor com o comando:
```
bundle exec rake server <---- Servidor está a escuta na porta 4242
```
Agora, abra teu navegador web favorito e digite na barra de URL:
```
http://localhost:4242/hello
```
A mensagem `Hello` de resposta deve aparecer! 

### Fluxo HTTP
A URL digitada na barra de endereço é basicamente um _pedido HTTP_ feito pelo cliente HTTP (navegador) ao servidor remoto HTTP. Vamos analisar a estrutura de uma URL:

- Protocolo (`http://`)
- Endereço do servidor: (`localhost:4242`)
- Mensagem HTTP (path, `/hello`)

Esta URL vai gerar um pedido semelhante a este:
```
GET /hello HTTP/1.1\r\n\r\n
```
Exatamente como descrevemos no nosso teste!

## Conclusão
Nesta sessão vimos como deixar nosso server compatível com mensagens HTTP e também vimos como que o navegador é um tipo de cliente HTTP já pronto para enviar mensagens HTTP. 

Não existe mágica. HTTP não é uma aplicação, não é uma ferramenta, tampouco uma linguagem. É um formato de mensagens que trafega pelo TCP. Sabendo isto, conseguimos entender melhor como fazer debugging eficiente de mensagens enviadas ao servidor, desde que este faça bom uso dos `logs`. 