Para que nossa aplicação seja desenvolvida para a `Web`, convém, antes de tudo, que ela esteja disponível para a rede global de computadores (`Internet`). De modo a deixá-la "aberta" para a internet, o primeiro passo é configurar o seu caminho de transmissão de dados na rede. 

O [TCP (Transmission Control Protocol)](https://www.tutorialspoint.com/data_communication_computer_network/transmission_control_protocol.htm) é um protoco de propósito geral, utilizado para transmitir informações na Internet. 

Por ser um protocolo, há uma série de regras que precisam ser implementadas, tanto do lado de quem "serve" os dados (servidor), quando de quem "consome" os dados (cliente). Podemos ver aqui claramente uma típica arquitetura cliente-servidor:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1c/Cliente-Servidor.png/444px-Cliente-Servidor.png)

Explicado de forma bem resumida, para trabalhar com TCP precisamos criar endpoints (`sockets`) no computador, que serão disponibilizados através de portas de comunicação utilizando o filesystem do sistema operacional do servidor ou cliente. 

Cada porta tem um código numérico, que pode ser entre 0 e 65535. Algumas portas são reservadas para aplicações específicas e especiais na Internet, como é o caso da porta 80 para aplicações HTTP, 22 para SSH, 25 para SMTP dentre outros. Convém sempre utilizar um número alto para aplicações de propósito geral e que não se enquadram em formatos especiais. 

Após a aplicação estar disponível na porta, já está pronta para ser entregue para a Internet utilizando um protocolo de transporte, como o TCP. 

A maioria das linguagens de programação possui suporte ao protocolo TCP, o que facilita abstrações de alto nível a quem desenvolve aplicações para a Internet. A biblioteca padrão do Ruby possui tal suporte para criar um TCP server, através da classe `TCPServer`.

Primeiramente, vamos criar um diretório chamado `app` na raiz _deste_ projeto - assumindo que você já fez o clone do projeto em teu ambiente de desenvolvimento -, onde iremos colocar a maioria dos arquivos necessários para o funcionamento da aplicação. 
```
mkdir app
```
Em seguida, criamos o arquivo `server.rb` dentro de `app`, que será a base da nossa aplicação. No topo, devemos incluir/fazer referência ao arquivo da biblioteca padrão, chamado "socket":
```
require 'socket'
```
Isto permite que as classes públicas no arquivo padrão do Ruby estejam disponíveis para uso no nosso `app/server.rb`. A título de curiosidade, pode também verificar o código fonte do socket no [projeto Github do Ruby](https://github.com/ruby/ruby/blob/master/ext/socket/lib/socket.rb#L1276), que é open-source. 

Agora, utilizar a classe `TCPServer` para criar um TCP socket numa porta qualquer, por exemplo `4242`:
```
socket = TCPServer.new(4242) # cria um socket TCP na porta 4242
```
Quando a aplicação terminar o trabalho que precisa ser feito, é necessário fechar o socket para liberar a porta do computador de modo a não deixá-la bloqueada:
```
socket.close
```
Agora, o código completo deste que é um minúsculo TCP server em Ruby:
```
require 'socket'

socket = TCPServer.new(4242)

puts "Listening to the port 4242..."

socket.close
```
Ao executar o server `ruby app/server.rb`, você vai ver que o processo do Ruby inicia, imprime a mensagem na tela e depois termina. Isto porque apenas criamos o socket e em seguida o fechamos. Podemos colocar uma função `sleep` que deixa o código bloqueado naquela linha alguns segundos, antes de passar para a linha seguinte:
```
require 'socket'

socket = TCPServer.new(4242)

puts "Listening to the port 4242..."

sleep 60 # bloqueia durante 1 minuto (60 segundos)

socket.close
```
Em outro terminal, execute o comando `lsof` para mostrar os sockets abertos do sistema operacional:
```
sudo lsof -i tcp:4242

=> COMMAND   PID    USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
ruby    16384 leandro   10u  IPv6 0x9d048113636a69f7      0t0  TCP *:4242 (LISTEN)
```
Ao fim de um minuto, poderá confirmar que o `lsof` já não retorna mais nada na porta `4242` pois o `processo` do nosso server chegou ao fim.

## Conclusão
Esta foi nossa primeira sessão com o intuito de explicar conceitos básicos de transmissão de dados para aplicações na Internet. Na próxima sessão iremos implementar um cliente que envia e recebe mensagens do servidor. 
