[Na sessão anterior](https://github.com/leandronsp/yata/wiki/002---TCP-Client-em-Ruby) criamos um cliente TCP e vimos um pouco do funcionamento dos sockets TCP. 

A partir de agora, já conseguimos fazer com que nosso cliente envie mensagens/pedidos para o servidor:

`clients/tcp_client.rb`
```
require 'socket'

# Cria conexão com o servidor na porta 4242
server = TCPSocket.open('localhost', 4242)

# Envia uma mensagem para a conexão
server.puts "Hello, server!"

# Encerra a conexão
server.close
```
Entretanto, ao executar o código do client, vemos que do lado do servidor não chega mensagem alguma. 

Na verdade a mensagem foi entregue ao servidor, mas não estamos fazendo nada com a mensagem. Precisamos capturá-la para imprimir na tela:

`app/server.rb`
```
require 'socket'

socket = TCPServer.new(4242)

loop do
  # Quando acontece uma nova conexão, precisamos atribuí-la a alguma variável de modo a podermos manipulá-la
  client = socket.accept
  
  # Lê qualquer informação enviada pelo cliente
  client_request = client.gets

  # Agora sim, podemos imprimir a mensagem/request do cliente
  puts "Client request: #{client_request}"
end

socket.close
```
Ao correr novamente o código, vemos que a mensagem é mostrada corretamente no output do servidor. 

### Encerrando conexões
Há um pequeno problema no código do nosso server. Para verificá-lo, execute o código do cliente pelo menos 4 vezes. Ao listar os sockets abertos:

`sudo lsof -i tcp:4242`
```
COMMAND   PID    USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
ruby    45703 leandro   10u  IPv6 0x9d048113636a5797      0t0  TCP *:4242 (LISTEN)
ruby    45703 leandro   11u  IPv6 0x9d048113636a3f17      0t0  TCP localhost:4242->localhost:58532 (CLOSE_WAIT)
ruby    45703 leandro   12u  IPv6 0x9d04811363289697      0t0  TCP localhost:4242->localhost:58583 (CLOSE_WAIT)
ruby    45703 leandro   13u  IPv6 0x9d0481136328cdb7      0t0  TCP localhost:4242->localhost:58585 (CLOSE_WAIT)
ruby    45703 leandro   14u  IPv6 0x9d0481134405fcb7      0t0  TCP localhost:4242->localhost:58586 (CLOSE_WAIT)
```
Temos 4 sockets virtuais abertos pelo servidor, no momento em que foi estabalecida cada conexão, em estado `CLOSE_WAIT`.

Isto é, o servidor não está encerrando estas conexões com cada cliente dentro do nosso loop. Para resolver isto, basta adicionar `client.close` como sendo a última linha do `loop`, reiniciar o servidor, correr o client novamente 4 vezes e depois podemos verificar que já não há mais sockets abertos desnecessariamente. 

### Fluxo do TCP
Já conseguimos identificar aqui um padrão que será muito importante para nossa aplicação futuramente. De forma geral, e dado que há um servidor à escuta numa porta específica, a comunicação entre qualquer cliente e este servidor ocorre de acordo os seguintes passos:

1. O cliente estabelece uma conexão com o servidor
2. O servidor aceita a conexão
