Neste momento, nosso `app/server.rb` está com muitas responsabilidades. Ao passo que adicionarmos mais regras de negócio, modificarmos mecanismos de persistência ou de manipulação de mensagens, este código sofrerá modificações por diversos motivos, sendo um potencial foco para bugs e problemas na aplicação. 

Um princípio muito comum no design de arquitetura de software é o _Princípio da Responsabilidade única_, do inglês [Single responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle), que traz como premissa básica que todo componente de software deve ter uma responsabilidade única, apenas _1 motivo para modificação_. No nosso caso, claramente nosso server terá diversos motivos para modificação, violando assim este importante princípio. 

- Manipulação de sockets
- Processamento de pedidos: leitura das linhas no socket e roteamento para a lógica correta)
- Regra de negócio: leitura e persistência de modelos do domínio (email)