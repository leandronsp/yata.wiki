Após o refactoring, e ao analisarmos o `RequestProcessor`, verificamos que este possui muitas responsabilidades:
```
class RequestProcessor
  def self.process(request)
    lines = request.split("\n")

    first_line, second_line = lines.values_at(0, 1)

    if first_line == "GUARDAR email"
      email = second_line.chomp

      save_to_db(email)

      "CRIADO\nEmail <#{email}> guardado com sucesso"
    elsif first_line == "GET email"
      email = second_line.chomp

      exist_in_db?(email) ? "OK\n#{email}" : "NotFound"
    end
  end

  private

  def self.save_to_db(email)
    File.write('./db/emails.txt', email)
  end

  def self.exist_in_db?(email)
    content = File.read('./db/emails.txt')
    emails = content.split("\n")

    emails.include?(email)
  end
end
```
- Processamento de mensagens
- Manipulação da regra de negócio (leitura e persistência na BD)
- Estrutura e representação da resposta que será enviada ao client

Para então aplicarmos o SRP, podemos separar a responsabilidade da _manipulação da regra de negócio_ e _representação da resposta_ para outras classes, deixando esta apenas com a responsabilidade do processamento de mensagens.

A manipulação da regra de negócio é o que define a _modelagem_, algo que pode ser representado com o termo `Model`. A representação da resposta do Model pode é o que define a _visualização_ da resposta, o que pode levar com a terminologia `View`. 

Para conseguirmos de alguma forma _controlar_ o fluxo do que é manipulado pelo `Model` e apresentar através de uma `View`, podemos criar uma classe que representará nosso `Controller`. 

Assim, emerge-se um padrão arquitetural de software muito conhecido para divisão de responsabilidades em camadas, chamado "Model-View-Controller", ou `MVC`. 

### O que é um Controller
O _Controller_ passa a ser o responsável por tratar o _pedido_ e realizar uma _ação_, que será executada no contexto de um _Model_. A resposta desta ação é então enviada par aa _View_, que irá representar a informação no formato desejado pelo client.

### O que é um Model
Muito se discute sobre o que representa o _Model_ em uma arquitetura MVC. É bem comum este ser representado por uma _classe_ única, responsável por diversas operações de negócio como validações, leitura e persistência na base de dados, violando assim o SRP. 

Entretanto o padrão MVC não impõe este tipo de abordagem, pelo que há alternativas com diferentes nomenclaturas, ou um conjunto de classes que, executadas dentro de um _contexto ou ação_, representam o `Model` do MVC. 

Para este projeto, vamos inicialmente abordar o `Model` da seguinte forma:

- uma classe _Model_ que representa a _entidade_ de dados (apenas atributos)
- uma classe _Repository_ que representa as operações de persistência no _Model_ (acesso à base de dados)
- uma class _Action_, que "conecta" Model com Repository, sendo assim indicada para um _contexto_ muito bem delimitado (ex. `CreateUserAction`)

Com isto, o _Controller_ pode apenas conhecer a _Action_, tendo como responsabilidade _realizar uma ação_ e _enviar a resposta da ação para a View_.

### O que é uma View
É a representação da informação em um formato específico pelo client. Pode ser txt, pdf, mp4, jpg, etc qualquer formato de arquivo e capaz de ser enviado como binário no socket TCP.

## Conclusão
Nesta sessão continuamos aplicando o SRP na nossa aplicação, o que naturalmente nos levou a um dos padrões arquiteturais mais importantes, o `MVC`. 

[O código deste PullRequest](https://github.com/leandronsp/yata/pull/13) contém todos os detalhes em código desta mudança. 

Ainda não temos _View_ implementada decentemente, o que será o foco da próxima sessão.