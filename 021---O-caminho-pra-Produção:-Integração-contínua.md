Neste momento temos uma aplicação web muito simples em Ruby, que contempla apenas uma página de login e outra de registro, ambas ainda com um layout muito rudimentar (e nada bonito).

Vamos trabalhar com o cenário onde apenas estas duas páginas fazem parte da primeira versão de nosso projeto, também conhecido como _MVP_ -  [Minimum Viable Product](https://en.wikipedia.org/wiki/Minimum_viable_product). Podemos listar algumas vantagens em entregarmos para o cliente o projeto ainda no início (incompleto):

- Validação dos primeiros requisitos
- Feedback antecipado do cliente sobre o andamento do projeto
- Ajustes e iterações mais curtas entre projeto técnico e cliente

Este tipo de abordagem enquadra-se no [_desenvolvimento de software ágil_](https://en.wikipedia.org/wiki/Agile_software_development#The_Agile_Manifesto), que tem como premissa básica o feedback loop constante para que o projeto não seja entregue ao fim com *muitas* falhas de requisitos. Partindo do ponto em que a comunicação é o critério mais importante para qualquer tipo de projeto, os ciclos iterativos ajudam a refinar quaisquer tipos de falhas na comunicação ainda nas etapas iniciais, permitindo portanto que o projeto possa refletir a real necessidade dos interessados.

### Integração contínua
O feedback constante com os interessados requer que a aplicação seja sempre atualizada agregando valor e com o _menor impacto possível_ no processo de desenvolvimento, isto é, as "entregas" devem ser frequentes e curtas proporcionando um ambiente de rápida resposta aos problemas que possam surgir. Cada atualização deve ser curta o suficiente para proporcionar fácil percepção do valor agregado. 

Com isto, as pessoas que trabalham no desenvolvimento do projeto devem, com frequência, _integrar_ o código no conjunto principal, para que a atualização possa ser _entregue_ ao cliente. A esta integração frequente, chamamos de _Integração Contínua_, ou [Continuous Integration, o famoso "CI"](https://en.wikipedia.org/wiki/Continuous_integration). 

Num ambiente de CI, além da integração de código entre todos que desenvolvem o projeto, é comum correr também de forma automática os _testes automatizados_ do projeto, garantindo assim que cada integração (ou "commit") possa ser entregue sem quebrar as regras de negócio definidas pelos testes. 

Como nosso projeto já possui testes automatizados com o comando `rake test` e `rake e2e`, isto basta para colocarmos no nosso "servidor" de integração contínua. 

### Github Actions
O Github, além de ser um produto para _hospedagem_ de código (repositórios), também oferece outros tipos de serviços, dentre eles _integração contínua_. A vantagem é que, pelo facto de já estarmos utilizando-o para repositório do nosso projeto, configurar uma `Action` para o processo de integração e testes é muito simples. Na página do projeto no Github, há uma tab chamada "Action", que traz uma lista de templates para diversos tipos de projetos, incluindo projetos `Ruby`. 

O processo pode ser feito todo pelo Github, que ao fim, irá criar um arquivo semelhante a este no projeto:

`.github/workflows/tests.yml`
```
name: Ruby - Tests

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:

    runs-on: ubuntu-latest
    strategy:
      matrix:
        ruby-version: ['2.7', '3.0']

    steps:
    - name: Checkout
      uses: actions/checkout@v2
    - name: Set up Ruby
      uses: ruby/setup-ruby@v1
      with:
        ruby-version: ${{ matrix.ruby-version }}
        bundler-cache: true # runs 'bundle install' and caches installed gems automatically
    - name: Prepare DB
      run: bundle exec rake prepare_db
    - name: Run Unit tests
      run: bundle exec rake test
    - name: Run E2E tests
      run: bundle exec rake e2e
```
Em resumo, este _workflow_ define o seguinte fluxo de integração:

- O "gatilho" para ativar este workflow é a cada commit em Pull Requests ou a cada commit na branch _main_
- Uma nova máquina virtual com o `ubuntu` vai ser criada no Github a cada vez que o workflow é ativado
- Nesta máquina virtual, o Github irá fazer clone da branch do Pull Request, instalar o Ruby, correr o bundle e correr os testes automatizados
- A máquina virtual é apagada

Se o workflow terminar com _sucesso_, no caso em que todo o setup corra bem assim como os testes automatizados, o Github adiciona um "check verde" no Pull Request, para que assim o PR possa ser integrado à branch principal (main).

Se o workflow terminar com _falha_, seja no setup ou algum teste que teve a regra de negócio quebrada, o Github adiciona um "check vermelho: no PR, para que assim a pessoa que desenvolve possa corrigir o que for necessário antes de ser integrado à branch principal. Após correção e novo commit no PR, um novo _workflow_ é acionado e o processo se repete.

## Conclusão
Neste sessão vimos um resumo da importância de entregas contínuas, o que nos levou primeiramente a implementarmos _integração contínua_ com Github Actions. O Github [possui uma documentação vasta](https://docs.github.com/en/actions) para as Actions, que pode ser explorado para cenários bastante complexos de desenvolvimento.


