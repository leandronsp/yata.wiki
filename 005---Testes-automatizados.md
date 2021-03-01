Como vimos na [sessão 4](https://github.com/leandronsp/yata/wiki/004---mensagens-estruturadas-no-TCP), nossa aplicação já está ganhando forma e é capaz de trocar mensagens estruturadas através do TCP. 

Com adição de complexidade, faz-se necessário garantir que tais alterações no código não prejudiquem o funcionamento anterior da aplicação. Ou seja, temos que testar nossa aplicação e realizar todos os testes anteriores manualmente. Improdutivo, não?

### Automação de testes
Uma técnica muito importante em desenvolvimento de software é a [automação de testes](https://pt.wikipedia.org/wiki/Automação_de_teste). Com testes automatizados, temos uma maior garantia de que novas adições e correções não vão prejudicar o comportamento normal da aplicação. Quanto mais _bons_ testes adicionamos, maior essa garantia. 

### Desenvolvimento orientado a testes
[TDD](https://pt.wikipedia.org/wiki/Test-driven_development), do inglês "Test Driven Development", é uma prática de desenvolvimento onde primeiro se escreve o teste com a `expectativa desejada` antes da implementação do código. Tal prática conduz a um desenvolvimento por ciclos, onde cada ciclo corresponde a 3 etapas:

- 🔴 Escrever um teste pequeno com a `expectativa desejada`. O teste deve estar no estado _failed_ (Red), pois nesta etapa não existe uma implementação que o faça mudar de estado
- 🟢 Implementar o código necessário para que o teste mude de estado para _passed_ (Green) 
- 🔵 Refatorar o código e o teste

Este ciclo deve ser repetido para o próximo teste, e mais quantos testes forem necessários. 

TDD tem sido demonstrada como sendo uma prática muito útil, pois ajuda a quebrar problemas grandes em problemas menores, ajuda a guiar o design e qualidade do código e também ajuda a ter uma boa cobertura de testes automatizados. 

### Testes para a nossa aplicação
Em termos de `client`, para o momento não vale a pena criarmos testes pois nosso client tem sido até agora, na verdade, _nosso teste_. Porém manual, pois temos sempre de correr o comando `ruby clients/tcp_client.rb` no terminal. Sem mencionar que, à medida que adicionamos mais mensagens para serem enviadas ao servidor, teremos de desenvolver clients mais versáteis ou até mesmo repetir muito código a fim de termos _vários clientes_.

Já no servidor, podemos nos beneficiar muito dos testes automatizados pois é nele que estará toda a lógica da nossa aplicação. 

### Como testar nosso servidor
Neste momento, vamos adotar uma estratégia de _testes de integração_, onde testamos o envio de mensagens para o servidor através do TCP, bem como as mensagens que o servidor responde. 

Para tanto, nosso teste precisa `simular um client`. E com isso, precisamos garantir que o servidor esteja iniciado, caso contrário os testes falham. 

Nossos testes ficarão num diretório chamado `tests`, que deverá ficar na raiz do projeto:
```
mkdir tests
```
Como nosso servidor está em `app/server.rb`, convém que utilizemos a convenção do mesmo caminho no diretório dos testes, portanto:
```
mkdir tests/app
touch tests/app/server_test.rb
```
A primeira linha do nosso arquivo deve incluir o arquivo de testes da biblioteca padrão do Ruby:
```
require 'test/unit'
```
Com isso temos acesso a todas as classes de teste que estão na biblioteca padrão. 

Agora, vamos declarar nossa classe de teste que [deve _herdar_](http://shipit.resultadosdigitais.com.br/blog/composicao-e-heranca-no-ruby/) de `Test::Unit::TestCase` do Ruby.
```
class ServerTest < Test::Unit::TestCase
end
```
Então, podemos implementar nosso primeiro teste básico, que por exemplo chama um método que soma 2 números:
```
class ServerTest < Test::Unit::TestCase
  def test_2_plus_2_is_4

    # Compara 2 argumentos. Um é o resultado da chamada de um método. O outro, o número 4.
    assert_equal sum(2, 2), 4

  end
end
```
Ao rodar o teste `ruby test/app/server_test.rb`, vemos o seguinte resultado:
```
