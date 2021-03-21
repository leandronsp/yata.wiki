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

### AWS
Neste projeto vamos utilizar a AWS pelo facto de ser um provider bastante seguro e que oferece diversos serviços úteis na Cloud. Apesar de existirem outras opções com preços mais acessíveis a pequenos projetos, aprender a trabalhar com AWS é muito importante visto que é utilizado por muitas empresas, pelo que também não difere muito, em termos de conceitos e utilização, de outros providers. O importante é que, antes de tudo, estamos gerenciando nossos recursos em um _VPS_, não importa onde esteja. 

AWS também oferece [um ano gratuito em seus principais serviços de VPS](https://aws.amazon.com/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc) para novas contas criadas.

#### Criando um servidor para nossa aplicação
O principal serviço da AWS para VPS é o [EC2](https://aws.amazon.com/ec2/features/), que tem diversos serviços para gestão de _instâncias_ (máquinas virtuais), armazenamento, regras de acesso, load balancers etc. Com EC2 temos o necessário para colocar a aplicação em "produção".

Temos 2 formas de gerenciar nossos recursos na AWS:

- [Console Web](https://aws.amazon.com/console/), onde se faz tudo pelo navegador
- [AWS CLI](https://aws.amazon.com/cli/), um executável que podemos configurar em nossa máquina e fazer praticamente tudo através da nossa máquina. Só basta um terminal...

Entretanto, para criar a conta, é necessário utilizar o navegador. Uma vez criada a conta, já podemos começar a utilizar o CLI.

#### AWS CLI
Assumindo que o executável foi instalado no computador e devidamente configurado com as credentiais de user em ~/.aws/credentials`, vamos testar o CLI com o seguinte comando:
```
aws iam list-users
```
Se a configuração foi feita corretamente, o resultado deverá ser similar a este:
```
{
    "Users": [
        {
            "Path": "/",
            "UserName": "my-user",
            "UserId": "AXKSFPSLDS2334SS",
            "Arn": "arn:aws:iam::999999:user/my-user",
            "CreateDate": "2018-04-15T10:28:20+00:00",
            "PasswordLastUsed": "2021-03-16T14:14:29+00:00"
        }
}
```
Para começarmos a criar nossa instância no EC2, temos de executar [comandos específicos](https://docs.aws.amazon.com/cli/latest/reference/ec2/) para o serviço `aws ec2 <command>`, tais como:

- `aws ec2 create-security-group {options}` <--- Cria regras de acesso à instância (similar a um "firewall")
- `aws ec2 create-key-pair {options}` <---- Cria uma chava para acesso SSH à instância
- `aws ec2 run-instance {options}` <------- Cria a instância

### Gerenciando o estado da infra-estrutura
O quê acontece se executarmos os comandos do CLI repetidas vezes? Muito provavelmente, os comandos vão retornar com erro informando que os recursos com aqueles nomes/IDs já foram criados. Teríamos que ter uma forma de _controlar o estado_ da infra-estrutura de modo a ignorarmos o que já foi feito e aplicar apenas as mudanças necessárias. 

### Automatizar infra-estrutura com código
Para fazer isto, teríamos que _criar scripts com linguagens de programação_ que, utilizando a API do AWS CLI, fariam esta gestão do estado bem como versionamento de todos os comandos que foram executados, para facilitar resolução de potenciais problemas e auditoria. Estes scripts poderiam ser criados com _ShellScript, Python, Ruby, Go, etc_, enfim, qualquer linguagem que facilite a automação. Muitas equipes fazem uso massivo de _shell script e python_ para isto, por serem tecnologias amplamente utilizadas em plataformas _UNIX-like_, como Linux.

Entretanto, criar tais scripts consomem tempo e, como a maior parte das pessoas que desenvolvem precisam passar a maior parte do tempo _criando features para o produto final_, ferramentas como [Terraform](https://www.terraform.io) e [Pulumi](https://www.pulumi.com) acabam por ajudar a automatizar a [_infra-estrutura com código_](https://en.wikipedia.org/wiki/Infrastructure_as_code), ou "Infrastructure as Code" (IaC).

