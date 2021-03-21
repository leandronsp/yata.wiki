[Na última sessão](https://github.com/leandronsp/yata/wiki/021---O-caminho-pra-Produção:-Integração-cont%C3%ADnua) vimos como utilizar _integração contínua_ para garantir que o código do projeto está constantemente sendo atualizado, integrado e testado. O quê é necessário então para colocar a aplicação disponível para o cliente?

### Entrega contínua
Muito se discute sobre o significado do tempo _entrega contínua_, mas se buscarmos um termo prático, significa _entregar para o cliente_, ou seja, fazer com que a aplicação fique disponível cliente e atualizada com a última versão do código (branch principal). A esta prática chamamos de [_Continuous Delivery_](https://en.wikipedia.org/wiki/Continuous_delivery), ou "CD".

### Entrega contínua NÃO É Deploy contínuo
A principal premissa da entrega contínua é que seja estabelecido um  processo de ciclos de desenvolvimento curtos, permitindo que o processo de entrega seja repetitível, tornando assim a entrega confiável. Este processo é feito geralmente de forma manual, em muitos projetos sendo feito com um _comando simnples_, um botão, ou algum mecanismo que faça o estímulo para a entrega (deploy). 

Entretanto também muito se fala do _deploy contínuo_, ou [Continuous Deployment](https://en.wikipedia.org/wiki/Continuous_deployment), que é o processo de automatizar a entrega do software. 

Por enquanto, e por causa da simplicidade, neste projeto vamos trabalhar com _entrega contínua_, deixando o _deploy contínuo_ para sessões futuras. 

### Acesso à aplicação
Neste momento, a forma que utilizamos para acessar a aplicação é através da URL `http://localhost:4242/`. Isto funciona se o fizermos a partir do nosso computador (desde que tenhamos subido a aplicação na porta), mas para pessoas que queiram acessar de outros computadores, não o irão conseguir pois o endereço `localhost` sempre aponta para o [IP](https://en.wikipedia.org/wiki/IP_address) `127.0.0.1`, que é o IP local de todo e qualquer computador. 

Para expor a aplicação publicamente _a partir de nosso computador_, teríamos que configurar túneis de rede entre outras coisas relativas a _networking_, o que seria um disperdício, mesmo porque não faz sentido nosso computador servir a versão para o cliente, pois isto nos obrigaria a tê-lo sempre ligado. 

#### Cloud
Para garantir que a aplicação vai funcionar em algum _computador ligado à internet_, 24 horas por dia, 7 dias por semana, precisamos de um servidor privado e "virtual", ou seja, este servidor tem de estar acessível apenas por nós remotamente, não importando onde esteja _fisicamente_.

Precisamos, portanto, de [computação em nuvem](https://en.wikipedia.org/wiki/Cloud_computing), termo muitas vezes referido por apenas "cloud".

#### Cloud providers e VPS
Cloud provider é basicamente uma organização que detém um conjunto de máquinas físicas em determinadas localizações no planeta, e que disponibiliza estas máquinas para uso privado de outras pessoas e empresas, utilizando técnica de [_virtualização_](https://en.wikipedia.org/wiki/Virtualization). Este tipo de serviço é também conhecido como [Virtual Private Server](https://en.wikipedia.org/wiki/Virtual_private_server), ou `VPS`.

Com a consolidação da web como principal forma de comunicação e interação, ao longo dos últimos anos a oferta de cloud providers tem aumentado consideravelmente. Dentre os principais providers utilizados por empresas, podemos destacar: _Amazon Web Services (AWS), Microsoft Azure, Google Cloud Platform (GCP) e Digital Ocean_. Há ainda outros que oferecem VPS de qualidade a preço acessível, como _Linode_ e _Vultr_.
