Agora que temos nosso servidor capaz de responder mensagens no formato HTTP, vmaos então recapitular um fluxo básico de mensagens:
```
Request:
GET /users/123 HTTP/1.1

Response:
HTTP/1.1 200

test@example.com
```
Vemos que o _tipo_ de conteúdo no _response_ é indiferente, sendo neste caso um simples `texto`. Podemos, inclusive, enviar para o client um _header_ declarando o tipo de conteúdo:
```
HTTP/1.1 200
Content-Type: plain/text

test@example.com
```
Desta forma, algum _client_ que esteja preparado para mostrar o conteúdo em plain text, pode tomar alguma decisão baseando-se no `Content-Type` informado pelo servidor.

### Conteúdo Hipertexto
Quando estamos utilizando uma rede global como a internet, é natural que busquemos formas interativas de comunicação. Um simples texto, na maioria dos casos, não é suficiente, pelo que é necessário que o _tipo_ do conteúdo possa ser enriquecido com imagem, animações, sons ou até mesmo frames dinâmicos (vídeos). A este tipo de conteúdo chamamos de _Hipertexto_.

### O "H" do HTTP
Já falamos um pouco sobre o HTTP na última sessão, mas o "H" da sigla significa `Hipertext` justamente para atender a uma demanda de enviar um texto "enriquecido" através do TCP. Vimos anteriormente a utilização do response header `Content-Type`, sendo este header que dá a capacidade do protocolo suportar conteúdo enriquecido em diversos formatos/tipos:

- plain/text
- application/pdf
- image/jpeg
- video/mpeg

...entre diversos outros tipos. [Confira aqui](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types) a lista oficial de tipos suportados pelo HTTP. 

### Estruturar conteúdo hipertexto
Com o uso massivo da internet e a necessidade de comunicação via hipertexto, veio também a necessidade de estruturar este tipo de informação, de forma que o conjunto de `variados tipos de elementos` (multimídia) no hipertexto fossem agrupados a um único _documento_. Adicione a este documento a capacidade de "criar marcações" estruturais para organizar os elementos no documento, então cria-se um conceito muito importante que é a base para o que entendermos por [web](https://en.wikipedia.org/wiki/World_Wide_Web#HTML): o "Hypertext Markup Language", ou [HTML](https://en.wikipedia.org/wiki/HTML). 

HTML é uma _linguagem de marcação_ utilizada para organizar elementos hipertexto, suportada por praticamente todos os navegadores web modernos. Um navegador como o Chrome, IE ou Firefox é capaz de interpretar HTML e renderizar a informação de acordo com o que foi "marcado". Para organizarmos elementos no documento, fazemos uso de `HTML tags`.

Inclusive, o HTTP fornece um tipo de conteúdo específico para HTML: `text/html`. Com isto, concluímos então que um navegador web é, ao mesmo tempo, um _cliente HTTP_ e um _interpretador de HTML_, sendo a principal ferramenta utilizada para comunicação Web. 
