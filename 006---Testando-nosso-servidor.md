[Agora que estamos habituados ao ciclo de TDD](https://github.com/leandronsp/yata/wiki/005---Testes-automatizados-101), vamos apagar nossos métodos de teste que existiram apenas para efeitos didáticos, e construir um novo teste que envia um pedido para `GUARDAR email` ao nosso servidor, tal como quando desenvolvemos nosso client na sessão anterior.

Primeiramente, vamos conectar ao nosso server:
```
...
def test_save_email
  server = TCPSocket.open('localhost', 4242)
end
...
```
Ups, o teste falhou:
```
test/app/server_test.rb:8:in `test_save_email'
Error: test_save_email(ServerTest): NameError: uninitialized constant ServerTest::TCPSocket
```
Para termos acesso à classe `TCPSocket`, é preciso incluir o arquivo padrão do de sockets do Ruby no topo do arquivo:
```
require 'socket'
```
Agora, o teste falha com outra mensgem de erro:
```
test/app/server_test.rb:9:in `test_save_email'
test/app/server_test.rb:9:in `open'
test/app/server_test.rb:9:in `initialize'
Error: test_save_email(ServerTest): Errno::ECONNREFUSED: Connection refused - connect(2) for "localhost" port 4242
```
Temos então, que subir nosso servidor, que pelo visto, por aqui no meu computador não está ligado: `ruby app/server.rb`. Corro o teste novamente e:
```
1 tests, 0 assertions, 0 failures, 0 errors, 0 pendings, 0 omissions, 0 notifications
100% passed
```
Nice! Parece que nosso teste simulador de TCP client já consegue conectar ao nosso servidor. Mais ainda precisamos enviar a mensagem ao servidor e verificar que sua resposta é a que queremos:
```
...
def test_save_email
  server = TCPSocket.open('localhost', 4242)

  server.puts "GUARDAR email\nteste@acme.com" <--- request

  response = server.gets <--- response

  ## A resposta do servidor deve ser exatamente igual à expectativa desejada (primeiro argumento):
  assert_equal "CRIADO\nEmail <teste@acme.com> guardado com sucesso\n", response
end
...
```
Parece que temos um bom teste. Tudo indica que, se passar, nossa primeira mensagem estruturada estará coberta com teste automatizado. Mas...
```
test/app/server_test.rb:14:in `test_save_email'
<"CRIADO\n" + "Email <test@acme.com> guardado com sucesso\n">(UTF-8) expected but was
<"CRIADO\n">(ASCII-8BIT)
```
Esperávamos `"CRIADO\n" + "Email <test@acme.com> guardado com sucesso\n` mas a resposta foi `CRIADO\n`. Se lembrarmos deste exato problema na última sessão, vamos saber que que o `.gets` lê uma linha de cada vez. Temos que simular o iterador _também_ no teste:
```
...
def test_save_email
  server = TCPSocket.open('localhost', 4242)

  server.puts "GUARDAR email\nteste@acme.com"

  response = '' <--- precisamos concatenar uma string "default" com cada linha lida no socket
  while line = server.gets; response += line; end <--- concatena a response cada linha lida no socket

  ## Neste momento, nossa variável "response" já tem todas as linhas lidas so socket
  assert_equal "CRIADO\nEmail <teste@acme.com> guardado com sucesso\n", response
end
...
```
HUGE YAY, os testes passam! Mas não vamos esquecer de fazer o socket do server na última linha do método de teste:
```
def test_save_email
  ...
  server.close
end
```
### Red, green...REFACTOR!
A lógica do response pode ser re-utilizada para vários testes pois o padrão tem potencial para repetir. Vamos colocar a lógica do response num método à parte:
```
def test_save_email
  server = TCPSocket.open('localhost', 4242)

  server.puts "GUARDAR email\nteste@acme.com"
  response = read_response(server)

  assert_equal "CRIADO\nEmail <teste@acme.com> guardado com sucesso\n", response
  server.close
end

def read_response(server)
  response = ''
  while line = server.gets
    response +=  line
  end
  response
end
```
### Testando um novo tipo de mensagem
Imaginemos o cenário onde, além do nosso servidor ser capaz de guardar um email com a mensagem `GUARDAR email`, também iríamos querer um pedido para `GET email\ntest@acme.com`, de modo a sabermos se o email foi guardado no servidor. Ao que a resposta do servidor poderia ser:
```
OK\n
test@acme.com
```
Vamos então adicionar um teste ao nosso arquivo de testes:
```

`tests/app/server_test.rb`
...
def test_get_email
  server = TCPSocket.open('localhost', 4242)

  server.puts "GET email\nteste@acme.com"
  response = read_response(server)

  assert_equal "OK\nteste@acme.com\n", response
  server.close
end
...
```
Ao testar, vemos o teste falhando com a seguinte mensagem:
```
test/app/server_test.rb:21:in `test_get_email'
<"OK\n" + "test@acme.com\n"> expected but was
<"">
```
Ora, esperávamos `OK\test@acme.com\n` mas a resposta foi `""` (vazia). Provavelmente, nosso servidor não sabe como responder a este pedido.
Temos então de implementá-lo:

`app/server.rb`
```
...
if first_line == "GUARDAR email\n"                          
  email = second_line.chomp                                 
  response = "CRIADO\nEmail <#{email}> guardado com sucesso"
  client.puts response                                      
elsif first_line == "GET email\n"     <------------ Nova condicional, respondendo tbm a outro tipo de mensagem
  email = second_line.chomp                                 
  response = "OK\n#{email}"           <------------ Novo tipo de resposta                      
  client.puts response                                      
end
...                                                         
```
_Não esqueçamos de reiniciar o server_, rodar os testes novamente e..VOILÀ! #todosTestePassa

## Conclusão
Este sessão, em conjunto com a sessão 5, embora densa, nos permitiu criar a base de testes para adicionarmos mais funcionalidades ao nosso servidor. 

Nas próximas sessões vamos adicionar mais tipos de mensagens e explorar alguns padrões de organização de código para deixar nosso server escalável para manutenção.


 