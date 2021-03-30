Na home page, atualmente mostramos o email da pessoa que está autenticada:
```
Olá, test@acme.com!
```
Representado pelo HTML em `home/authenticated.html`, em que temos o seguinte trecho de código:
```
<p>Olá, {{email}}</p>
```
Mas caso este HTMl seja renderizado diretamente no navegador, o conteúdo mostrado será a tag `p` com o texto `Olá, {{email}}`, literalmente. Neste momento, resolvemos isto _dinamicamente_ no `HomeViewModel`, da seguinte forma:
```
class HomeViewModel
  def show(email)
    content = File.read('./app/views/home/authenticated.html')
    content.gsub("{{email}}", email)
  end
end
```
Ou seja, trocamos o email que foi enviado pelo Controller com o trecho `{{email}}` que está no HTML, `antes de enviar para o cliente`. Com isto, temos o email mostrado de forma correta no navegador. 

Entretanto, este exemplo é muito simples. Como poderíamos representar uma lista de tarefas de um determinado usuário da plataforma? Teríamos que representar da mesma forma, criando uma "variável" que seria substituída pelo ViewModel antes do resultado ser enviado ao cliente. 

Tendo como exemplo uma pessoa que tem 3 tarefas armazenadas na base de dados, podemos pensar que o resultado FINAL seria este:
```
<ul>
  <li>Arrumar a casa</li>
  <li>Estudar</li>
  <li>Preparar janta</li>
</ul>
```
Como representar isto com HTML dinâmico?
```
<ul>
  <li>{{tarefa_a}}</li>
  <li>{{tarefa_b}}</li>
  <li>{{tarefa_c}}</li>
</ul>
```
Num cenário em que a pessoa tem sempre 3 tarefas, nem mais, nem menos, isto seria fácil, apenas substituir como fazemos com o email, que sabemos que é sempre apenas _um e somente um_.