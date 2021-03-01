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

  server.puts "GUARDAR email\nteste@acme.com" <--- request

  response = server.gets <--- response

  ## A resposta do servidor deve ser exatamente igual à expectativa desejada (primeiro argumento):
  assert_equal "CRIADO\nEmail <teste@acme.com> guardado com sucesso\n", response
end
...
```

 