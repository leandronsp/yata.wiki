Recapitulando o fluxo de mensagens HTTP:
```
Request:
GET /users/123 HTTP/1.1

Response:
HTTP/1.1 200

test@example.com
```
Vemos que o _tipo_ de conteúdo na mensagem é indiferente, sendo neste caso um simples `texto`. Podemos, inclusive, enviar para o client um _header_ declarando o tipo de conteúdo:
```
HTTP/1.1 200
Content-Type: plain/text

test@example.com
```
Desta forma, algum _client_ que esteja preparado para mostrar o conteúdo em plain text, pode tomar alguma decisão baseando-se no `Content-Type` informado pelo servidor.

### Quando um texto simples não é suficiente
Vamos supor que o cliente precise mostrar o conteúdo
