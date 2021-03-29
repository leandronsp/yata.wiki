Neste momento nossa aplicação serve conteúdo CSS incorporado dentro dos arquivos HTML:
```
<style>
  body {
    font-family: Helvetica;
  }

  div.header {
    ...
  }
  ...
</style>

<div class="header">
  ...
</div>
```
Entretanto, conforme a aplicação cresce, este conteúdo CSS ganha tendência a ser repetido diversas vezes entre vários arquivos HTML. Como podemos fazer um bom _reuso_ deste CSS? Uma solução seria colocá-los em arquivos à parte, por exemplo `header.css, container.css, etc`, para depois ser adicionado ao HTML. 

Do lado do server, muito trabalho de manipulação de arquivos teria que ser feito. Mas a spec do HTML traz uma _tag_ muito útil, chamada `link`. No link, basta adicionarmos a URL onde está o caminho para o arquivo, pelo que o navegador fará o pedido por si próprio:
```
<head>
  <link rel="stylesheet" href="public/header.css">
  <link rel="stylesheet" href="public/container.css">
  ...
</head>
```
Desta forma, o fluxo do navegador pode ser descrito da seguinte forma:

- O primeiro pedido a `http://localhost:4242/home` é feito ao servidor
- O servidor responde com um conteúdo HTML
- O navegador começa a renderizar o HTML na página. Quando encontra os `links` de CSS no head do HTML, faz então os 2 pedidos de CSS adicionais ao servidor, espera a resposta e utiliza-a para continuar renderizando o resto do HTML na página até chegar ao fim do conteúdo.

### Servindo conteúdo CSS
Servir um conteúdo CSS é tão simples quanto servir qualquer outro tipo de conteúdo no HTTP. Com a diferença que no response header, temos que enviar `Content-Type: text/css` para que o navegador saiba que o conteúdo é CSS. Simples assim.

Como prática comum em desenvolvimento web, a este tipo de conteúdo CSS (e posteriormente, Javascript), chamamos de _conteúdo estático_, que é servido geralmente num diretório "público" no servidor, pois vai ser pedido por qualquer cliente HTTP e, a princípio, NÃO requer autenticação. 

Começamos pelo teste:
```
class StatisAssetTest < Test::Unit::TestCase
   include ServerTestHelper

   def test_css_asset
     server.puts(prepare_request("GET /public/yata.css"))

     assert remove_cr(response).match(/HTTP\/1\.1 200.*?/)
   end

   def test_asset_not_found
     server.puts(prepare_request("GET /public/wrooooong.css"))

     assert remove_cr(response).match(/HTTP\/1\.1 404.*?/)
   end
 end
```
Escrevemos o CSS no arquivo separado `public/yata.css`:
```
  body {
    font-family: Helvetica;
  }

  div.header {
    ...
  }
  ...
```
E pronto. Agora temos uma forma escalável de escrever e reutilizar CSS entre diversos arquivos HTML apenas com o link `<link rel="styleseet" href="public/yata.css">`.