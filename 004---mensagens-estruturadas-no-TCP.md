Neste momento já temos [uma forma bem simples](https://github.com/leandronsp/yata/wiki/003---Troca-de-mensagens-TCP) de enviar mensagens através do socket TCP. 

Entretanto, para que nossa aplicação possa ser capaz de trocar mensagens mais complexas, precisamos estruturar os tipos de mensagens. É necessário que, de acordo com o `pedido que o cliente faz`, o servidor `responda de forma diferente` para aquele pedido em específico. 

Vamos simular um cenário onde o cliente quer guardar uma informação no servidor, neste caso o `email`. Podemos estruturar este `pedido do cliente` em algumas partes:

- Ação/verbo: `GUARDAR`
- Objeto/assunto: `email`
- Valor: `leandro@acme.com`

Como este pedido poderia ser representado:
```
GUARDAR email
leandro@acme.com
```
Atenção que nossa mensagem está estruturada em 2 linhas. Para representar isto, a primeira linha deve levar com o caracter especial `\n` para que a mensagem seja corretamente entregue ao servidor. Desta forma, nosso cliente deve escrever a mensagem da seguinte forma:
```
GUARDAR email\n <--- quebra de linha
leandro@acme.com
```
Agora, vamos estruturar como deve ser a resposta do servidor:
```
OK\n
Email criado
```
### Casos excepcionais
Quando estamos desenvolvendo software, devemos sempre contar com casos excepcionais, pois assim conseguimos tratá-los e apresentar as mensagens corretas a quem estiver utilizando nosso software, seja alguém navegando pela plataforma ou até mesmo um cliente TCP.

O quê acontece caso nosso servidor não consiga guardar o email devido alguma falha? Indo além, o quê acontece caso o email já fora previamente guardado? Nestes casos, nosso servidor poderia `responder uma mensagem diferente`, orientando assim o cliente TCP a tomar a melhor decisão possível. 
```
ERRO_SERVIDOR\n
Ocorreu um erro inesperado
```
### Show me the code
Agora que temos nosso próprio "protocolo" para estruturar mensagens no TCP, vamos então modificar o cliente:

`clients/tcp_client.rb`
```
require 'socket'

server = TCPSocket.open('localhost', 4242)

# Envia request ao servidor
request = "GUARDAR email\nleandro@acme.com"
server.puts request

# Captura response do servidor
response = server.gets
puts response

server.close
```
Ao fazermos o teste, podemos verfiicar que no output do servidor é mostrado:
```
Client request: GUARDAR email
```
Mas o quê aconteceu com a segunda linha?

### Modificando o servidor para ler múltiplas linhas
Será necessário ler todas as linhas enviadas no socket, pois o método `.gets` lê uma linha de cada vez. Inicialmente, enquanto nossas mensagens têm apenas 2 linhas no máximo, uma solução simples poderia ser:

`app/server.rb`
```
.
.
first_line = client.gets <--- lê a primeira linha
second_line = client.gets <--- lê a segunda linha

puts first_line
puts second_line
.
```
Agora, já conseguimos ver no output do server todas as linhas da mensagem vinda do client request.

### Roteamento de mensagens
Ler as mensagens e mostrá-las no output não basta. Temos que verificar o conteúdo de cada linha e tomar uma decisão. Precisamos, `dada uma determinada condição`, encaminhar para a resposta correta, fazendo um bom uso do `roteamento de mensagens`.


