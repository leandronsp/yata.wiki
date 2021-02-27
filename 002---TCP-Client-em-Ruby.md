Na [última sessão](https://github.com/leandronsp/yata/wiki/001---TCP-Server-em-Ruby) desenvolvemos um TCP server básico. Entretanto, um servidor sem cliente é como fazer um software e ninguém o utilizar. 

Nesta sessão vamos criar um TCP client básico que envia e recebe mensagens do servidor. 

## Setup

- `mkdir clients` - cria um novo diretório na raiz do projeto, onde iremos colocar código relacionado aos nossos "clients"
- `touch clients/tcp_client.rb` - cria um arquivo vazio no diretório `clients`

Neste arquivo, assim como fizemos no código do server, temos de fazer require ao `socket` da biblioteca padrão do Ruby:
```
require 'socket'
```
Em seguida, utilizamos a classe `TCPSocket` (não confundir com `TCPServer`) para "conectarmos" ao socket já criado no servidor. A diferença entre as 2 classes é que `TCPServer` é utilizada sempre para criar um novo socket em alguma porta específica - sendo este o papel do `servidor` - , ao passo que a outra `TCPSocket` é utilizada para abrir/conectar a um socket previamente criado em algum lugar na rede, sendo este último o papel do `cliente`. 
```
# Aqui estamos conectando a um socket existente no endereço "localhost", que neste exemplo é nosso próprio computador.
# Mas poderia ser qualquer endereço IP da rede local ou pública, desde que naquele endereço exista um socket criado na porta 4242

TCPSocket.open('localhost', 4242)
```
Atenção que, caso o socket não esteja aberto, uma mensagem de erro parecida com esta irá aparecer na tela do processo do cliente:
```
Connection refused - connect(2) for "localhost" port 4242 (Errno::ECONNREFUSED)
```
É justamente este tipo de abstração que o TCP nos dá, permitindo conectar endpoints (sockets) em qualquer lugar que esteja disponível quer seja na rede privada local ou na rede pública de computadores, a famosa `Internet`.

Assumindo que no `server` temos um `sleep` de 60 segundos, vamos também colocar um `sleep` no cliente para vermos na ferramenta `lsof` os sockets abertos:

`app/server.rb`
```
require 'socket'

socket = TCPServer.new(4242)

sleep 60

socket.close
```
Conforme confirmamos na sessão anterior, ao executar `ruby app/server.rb` podemos ver o socket aberto durante 1 minuto:

`sudo lsof -i tcp:4242`
```
COMMAND   PID    USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
ruby    42840 leandro   10u  IPv6 0x9d048113636a5797      0t0  TCP *:4242 (LISTEN)
```
Agora, vamos fazer nosso cliente conectar ao servidor:

`clients/tcp_client.rb`
```
require 'socket'

server_connection = TCPSocket.open('localhost', 4242)

sleep 60

server_connection.close
```
Verifique que o processo do servidor ainda está ativo e execute o cliente: `ruby clients/tcp_client.rb`. Então, ao listar os sockets abertos você deve ver algo parecido com isto:

`sudo lsof -i tcp:4242`
```
COMMAND   PID    USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
ruby    42896 leandro   10u  IPv6 0x9d048113636a5797      0t0  TCP *:4242 (LISTEN)
ruby    42897 leandro   11u  IPv6 0x9d048113636a2077      0t0  TCP localhost:57240->localhost:4242 (ESTABLISHED)
```
A primeira linha é relativamente ao socket criado pelo servidor, na porta `4242`, onde ele está com status `LISTEN`, à espera de conexões. 
A segunda linha refere-se à conexão que o client abriu com o servidor. 

Repare que a segunda linha contém informações muito relevantes:
- `localhost:57240`, significa que o sistema operacional criou um novo endpoint - socket virtual -  para este cliente na porta `57240`. O valor é aleatório, sendo que a cada nova conexão que o `computador` faça a um socket de servidor, o número desta porta pode mudar. 
- `localhost:57240->localhost:4242 (ESTABLISHED)`, ambos endpoints, client e server estão devidamente conectados entre si.

Agora, vamos fazer uma modificação no nosso server. Ao invés da função `sleep`, vamos fazer o server ficar à espera de alguma conexão antes de continuar a execução. Ou seja, o servidor fica "parado", à espera, como se estivesse em `sleep`. A diferença é que, agora, vamos aceitar uma conexão podendo manipulá-la posteriormente para envio e recebimento de mensagens:

```
require 'socket'

socket = TCPServer.new(4242)

# Aqui, o servidor fica "bloqueado" à espera de alguma conexão, antes de continuar a execução do código
socket.accept

socket.close
```


