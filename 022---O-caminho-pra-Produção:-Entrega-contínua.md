[Na última sessão](https://github.com/leandronsp/yata/wiki/021---O-caminho-pra-Produção:-Integração-cont%C3%ADnua) vimos como utilizar _integração contínua_ para garantir que o código do projeto está constantemente sendo atualizado, integrado e testado. O quê é necessário então para colocar a aplicação disponível para o cliente?

### Entrega contínua
Muito se discute sobre o significado do tempo _entrega contínua_, mas se buscarmos um termo prático, significa _entregar para o cliente_, ou seja, fazer com que a aplicação fique disponível cliente e atualizada com a última versão do código (branch principal). A esta prática chamamos de [_Continuous Delivery_](https://en.wikipedia.org/wiki/Continuous_delivery), ou "CD".

### Entrega contínua NÃO É Deploy contínuo
A principal premissa da entrega contínua é que seja estabelecido um  processo de ciclos de desenvolvimento curtos, permitindo que o processo de entrega seja repetitível, tornando assim a entrega confiável. Este processo é feito geralmente de forma manual, em muitos projetos sendo feito com um _comando simnples_, um botão, ou algum mecanismo que faça o estímulo para a entrega (deploy). 

Entretanto também muito se fala do _deploy contínuo_, ou [Continuous Deployment](https://en.wikipedia.org/wiki/Continuous_deployment), que é o processo de automatizar a entrega do software. 

Por enquanto, e por causa da simplicidade, neste projeto vamos trabalhar com _entrega contínua_, deixando o _deploy contínuo_ para sessões futuras. 
