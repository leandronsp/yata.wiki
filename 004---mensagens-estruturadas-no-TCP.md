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
CRIADO\n
Email <leandro@acme.com> guardado com sucesso
```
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
Ler as mensagens e mostrá-las no output não basta. Temos que verificar o conteúdo de cada linha e tomar uma decisão. Precisamos, `dada uma determinada condição`, encaminhar para a resposta correta, fazendo uso do `roteamento de mensagens`, que nada mais é que implementar `estruturas condicionais` no Ruby, mais precisamente, `if-else`.

`app/server.rb`
```
...
loop do 
  client = socket.accept
  
  first_line = client.gets
  puts first_line

  second_line = client.gets
  puts second_line

  if first_line == "GUARDAR email\n" <--- não esquecer que nossa primeira linha do request tem o caracter de quebra de linha
    email = second_line
    response = "CRIADO\nEmail <#{email}> guardado com sucesso"
    client.puts response
  end

  client.close
end
...
```
Ao testar, vemos no `output do client` apenas a palavra "CRIADO", sem a mensagem de sucesso completa. Isto porque depois do `CRIADO` há a quebra de linha `\n`. Resolvemos isto no client da mesma forma que foi resolvida no servidor. 

Porém, como neste momento do lado do client não nos interessa a `manipulação por linha`, podemos imprimir todas as linhas utilizando a mesma técnica que fizemos em algumas sessões anteriores, que era evitar repetições do `socket.accept`: utilização de `iteradores`. 

Precisamos imprimir `ENQUANTO` houver linhas a serem lidas. Quando não houver mais linhas, o fluxo dentro do iterador `pára` e o código continua sua execução após o iterador. 

`clients/tcp_client.rb`
```
...
loop do
  next_response_line = server.gets
  puts next_response_line

  break if next_response_line.nil?
end
...
```
Podemos agora verificar que a mensagem chega completa. Mas o email parece estar com uma quebra de linha, colocando o término `guardado com sucesso` na terceira linha. 

Para entender este problema, precisamos primeiro entender que o método `puts` sempre coloca uma quebra de linha no final. Ou seja, nosso request chegou ao server da seguinte forma:
```
GUARDAR email\nleandro@acme.com\n <--- Repare a quebra de linha que o "server.puts" no client coloca no final
```
Olhando para o código do servidor, vamos fazer a seguinte análise:
```
...
second_line = client.gets <-- o gets consome a mensagem completa, incluindo a quebra de linha \n
...
```
Portanto, o valor da variável `second_line` é `leandro@acme.com\n`. Se devolvermos isto pro cliente, irá com a quebra de linha, causando o bug que temos no `output do cliente`, que é quebrar a linha do email fazendo o restante da mensagem ir pra terceira linha.

Pra resolver isto, temos de `remover` o `\n` do email. Então:

`app/server.rb`
```
...
if first_line == "GUARDAR email\n"
  email = second_line.chomp <--- o método chomp remove o último caracter da String!
  response = "CRIADO\nEmail <#{email}> guardado com sucesso"
...
```
Reiniciamos o servidor e tudo funciona!

## Conclusão
Neste sessão conseguimos estruturar melhor nossas mensagens TCP, fazendo que com tanto o cliente quando o servidor obedeçam a um `determinado padrão`. 

Já vemos que o código do nosso servidor está começando a ficar `mais complexo` com a adição de condicionais (roteamento de mensagens). Qualquer mudança neste código exigirá que façamos todos os testes novamente pra garantir que adição de código não quebre nosso programa, para evitar a introdução de `bugs`. No intuito evitar repetições nos testes, podemos _automatizá-los_, para que tenhamos um pouco mais de confiança e garantia que, à medida que nosso código fica mais complexo, continua também funcional.  







