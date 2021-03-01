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

- Pensar em pequenos passos (baby steps)
- Guiar o design do código baseado nestes pequenos passos
- Automatização de testes