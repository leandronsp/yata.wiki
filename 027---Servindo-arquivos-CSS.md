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