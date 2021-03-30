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
Num cenário em que a pessoa tem sempre 3 tarefas isto seria fácil, pois basta apenas substituir como fazemos com o email, que sabemos que é sempre apenas _um e somente um_. Contudo, sabemos que não é assim. As pessoas podem ter lista variadas de tarefas, desde ZERO até dezenas ou centenas. Representar isto de forma dinâmica não é trivial, pelo que precisamos criar um componente de _template dinâmico_.

### Criando o componente de templates
Podemos começar por escrever a primeira versão do componente que faz apenas uma substituição básica. Vamos listas algumas características muito importantes:

- O componente deve ter um estado interno e isolado, pois irá aplicar substituições no conteúdo, alterando o estado
- O componente deve receber o conteúdo original e fazer uma cópia para seu estado "interno"
- O componente deve receber comandos para aplicar substituição no seu estado (conteúdo)
- O componente deve prover um método de acesso ao estado atual do conteúdo

Vamos reparar na constante menção ao "estado interno". Esta característica é muito importante, pois o isolamento do estado ajuda a identificar problemas mais facilmente. Deixar o estado "compartilhado" entre componentes é uma péssima prática, sendo um dos principais motivos de bugs em software. 

Em Ruby, por definição, os objetos têm estado interno privado, entretanto o paradigma da linguagem disponibiliza meios de conseguirmos compartilhar o estado e expor detalhes internos, o que pode por diversas vezes levar a problemas inesperados de inconsistência no estado, entre outros problemas relacionados.

Mas fazendo bom uso da [programação orientada a objetos](https://pt.wikipedia.org/wiki/Orientação_a_objetos), onde utilizamos práticas para isolar, controlar e manipular o estado com comportamentos bem definidos, conseguimos criar componentes que são escaláveis de manter ao longo do tempo. 

Vamos começar então, criando o componente chamado `TemplateEngine`:
```
class TemplateEngine                                
  def initialize(content)                           
    @content = content.dup                          
  end                                               
                                                                                            
  def apply_substitution!(original_value, new_value)
    @content.gsub!(original_value, new_value)       
  end                                               

  def render                                        
    @content                                        
  end     
end                                                    
```
O `initialize` é o "construtor" do objeto, que recebe o conteúdo e guarda em seu estado interno `@content`, fazendo uma cópia (`.dup`). Apresentamos depois os 2 métodos restantes:

- `apply_substitution(original, new_value)`, que recebe o valor para ser substituído e o novo valor, e aplica a mudança no `@content` interno com `.gsub!`
- `render`, que apenas retorna o conteúdo atual do estado da variável `@content`

Com isto, temos um componente muito básico que pode ser utilizado da seguinte forma:
```
engine = TemplateEngine.new("<p>{{email}}</p>")

engine.apply_substitution!("{{email}}", "hello@acme.com")

print engine.render <------ <p>hello@acme.com</p>
```
Na próxia parte desta sessão vamos mostrar como fazer com que nosso `TemplateEngine` possa substituir conteúdo mais dinâmico como por exemplo listas de tamanhos variáveis. 

