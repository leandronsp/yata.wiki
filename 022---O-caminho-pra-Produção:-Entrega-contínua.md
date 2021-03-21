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

### Pulumi ou Terraform?
O Pulumi, assim como Terraform, suporta diversos cloud providers. Isto por si só é uma grande vantagem, pois caso haja a necessidade de mudar para outro provider no futuro, temos de fazer pouca mudança para ter a nova infra criada neste novo provider. Sem contar que podemos ter, no mesmo projeto, diversos providers ao mesmo tempo. 

A grande vantagem do Pulumi é que nos permite utilizar linguagens de programação que já estamos habituados (Python, Go, JS) para escrever os scripts, ao passo que Terraform possui sua própria "sintaxe". Mas ambas são ótimas para gerenciar o _estado da infra-estrutura_.

Para este projeto, *vamos utilizar o Pulumi* devido à flexibilidade na linguagem, pelo que iremos escrever nossos scripts em [Javascript](https://en.wikipedia.org/wiki/JavaScript). Para isto, temos de ter o NodeJS instalado em nosso computador, assim como [Yarn](https://yarnpkg.com), que iremos utilizar para adicionar as dependências de runtime.

## Provisionando a infra-estrutura com Pulumi
Além de [criar uma conta](http://pulumi.com), temos que [instalar](https://www.pulumi.com/docs/get-started/aws/begin/) o executável do Pulumi na nossa máquina local, assim como fizemos com AWS CLI. 

O Pulumi basicamente aborda 3 conceitos principais: 
- `Stack`, que é o conjunto de recursos que iremos gerenciar. Podemos ter diversas Stacks caso seja necessário.
- `Resource`, que é o recurso criado no cloud provider. O recurso sempre está relacionado a uma `Stack`
- `Configuration`, utilizada para colocarmos variáveis específicas e que serão utilizadas aquando na criação/atualização dos recursos

_O Pulumi vai buscar as configurações da AWS em `~/.aws/credentials` para quando executarmos os comandos._

Dentro do diretório `iac`, vamos criar o primeiro arquivo `Pulumi.yaml` que o Pulumi utiliza para ler e criar o projeto na nossa conta:

`Pulumi.yaml`
```
name: yata-iac       
runtime: nodejs  <--------- aqui definimos que o runtime para executar os scripts será nodejs, pois iremos escrever em Javascript
description: Yata IaC
```
Agora vamos criar a stack, a qual vamos dar o nome "prod":
```
pulumi stack init prod
```
Stack criada. Vamos que adicionar as dependências do runtime para o Pulumi utilizar o [runtime correto](https://www.pulumi.com/docs/intro/languages/):
```
yarn add @pulumi/pulumi
yarn add @pulumi/aws
```
Com isto, os arquivos `package.json` e `yarn.lock` foram adicionados ao projeto. Pronto, já podemos escrever o script `iac/index.js`. Começamos por adicionar os packages do runtime JS do Pulumi:
```
"use strict";                                                                                  
                                                                                               
const aws = require("@pulumi/aws");                                                            
const pulumi = require("@pulumi/pulumi");                   
```
Vamos também utilizar a configuração do Pulumi para buscar alguns valores que _são sensíveis e não deveriam estar no Git_:
```
let config = new pulumi.Config();
```
Agora, vamos criar os `security groups` com regras de segurança necessárias para a instância:
```
let securityGroupSsh = new aws.ec2.SecurityGroup("ssh-from-allowed-ip", {                      
  ingress: [                                                                                   
    { protocol: "tcp", fromPort: 22, toPort: 22, cidrBlocks: [config.require("ssh-from-ip")] },
  ],                                                                                           
  egress: [                                                                                    
    { fromPort: 0, toPort: 0, protocol: "-1", cidrBlocks: ["0.0.0.0/0"] },                     
  ],                                                                                           
  tags: {                                                                                      
    Name: "ssh-from-allowed-ip",                                                               
  }                                                                                            
});                                                                                            
                                                                                               
let securityGroupHttp = new aws.ec2.SecurityGroup("http", {                                    
  ingress: [                                                                                   
    { protocol: "tcp", fromPort: 4242, toPort: 4242, cidrBlocks: ["0.0.0.0/0"] },              
  ],                                                                                           
  egress: [                                                                                    
    { fromPort: 0, toPort: 0, protocol: "-1", cidrBlocks: ["0.0.0.0/0"] },                     
  ],                                                                                           
  tags: {                                                                                      
    Name: "http",                                                                              
  }                                                                                            
});    
  
let defaultSecurityGroup = pulumi.output(aws.ec2.getSecurityGroup({                           
  name: "default",                                                                            
}));
```
É importante criarmos um pair de chaves SSH para permitirmos acesso SSH à instância apenas com chaves:
```                                                                                                                                                                                  
let keyPair = new aws.ec2.KeyPair("playground-keypair", {                                      
  publicKey: config.requireSecret("ssh-public-key"),                                           
});   
```
Definimos então, qual _imagem_ queremos que o EC2 utilize para virtualização. Neste caso, vamos utilizar a mais recente da classe `Amazon 2 Linux instances`:                                                                                         
```
let ami = pulumi.output(aws.ec2.getAmi({                                                      
  filters: [                                                                                  
    { name: "name", values: ["amzn2-ami-hvm-*"] },                                            
  ],                                                                                          
  owners: ["137112412989"], // Amazon (public image)                                          
  mostRecent: true,                                                                           
}));                                                                                          
```                                                                                          
Por último, criamos a instância, utilizando os security groups e AMI previamente definidos:
```                                                                                  
let createInstance = function(name, size) {                                               
  return new aws.ec2.Instance(name, {                                                         
    tags: { Name: name },                                                                     
    instanceType: size,                                                                       
    vpcSecurityGroupIds: [defaultSecurityGroup.id, securityGroupSsh.id, securityGroupHttp.id],
    ami: ami.id,                                                                              
    keyName: keyPair.keyName,                                                                 
  });
}

let webInstance = createInstance("playground-webserver", "t3.micro"); 
exports.webUrl = pulumi.interpolate `http://${webInstance.publicDns}`;
```    
Estamos quase. Como estamos utilizando configuração para a `public-key` e tbm `ssh-from-ips`, temos de definir estas variaveis diretamente no Pulumi:
```
pulumi config set aws:region eu-west-3 <------- mudar
pulumi config set yata-iac:ssh-from-ip 42.42.10.10/42 <------ mudar

# Cria o keypair no computador local
ssh-keygen -t rsa -b 4096 -f ~/.ssh/playground-key

# A chave pública será utilizada pela AWS
cat ~/.ssh/playground-key.pub | pulumi config set --secret yata-iac:ssh-public-key
```
Se quiseremos um preview do que será feito na AWS:
```
pulumi preview
```
Para então, aplicarmos as mudanças:
```
pulumi up
```
Após a etapa de verificação e confirmação, Pulumi irá executar todas as instruções e guardar o estado, nos permitindo assim controlarmos nossa  infra-estrutura com segurança e versionamento.

Para confirmar, basta ir à Console Web EC2 (navegador) e verificar que a instância foi corretamente criada! No caso desta instância, a AWS nos forneceu uma URL de acesso HTTP: http://ec2-35-180-55-68.eu-west-3.compute.amazonaws.com. Se entrarmos, vemos uma página padrão da AWS!

## Deploy da aplicação na instância EC2
Uma vez a instância criada, tudo que temos de fazer é copiar os arquivos do nosso computadorn para o servidor, utilizando SSH, e depois correr o comando no servidor para que a aplicação seja servida. Assim, poderíamos acessar a aplicação pelo navegador: `http://ec2-35-180-55-68.eu-west-3.compute.amazonaws.com:4242` e esperar que funcionasse tal como temos em development. Portanto, as etapas para o deploy são:

- Entrar no servidor com SSH
- Instalar as dependências da aplicação (Ruby, C e suas dependências)
- Criar diretórios que não estão no Git (tmp, db)
- Copiar os diretórios necessários da nossa máquina para o servidor (app, config, lib, etc) com SCP
- Criar as variáveis de ambiente necessárias para a aplicação funcionar em produção
- Configurar um _daemon_ que será responsável por executar o comando "rake server" da aplicação. Vamos utilizar o [systemd](https://en.wikipedia.org/wiki/Systemd)

Por enquanto, para manter a simplicidade, vamos utilizar _Bash script_ para o deploy. Portanto, criamos o arquivo `deploy` e começamos a dividir as etapas. Primeira, instalar no servidor as dependências necessárias:
```
#!/bin/bash                                                                          
                                                                                     
REMOTE_HOST=paris-playground                                                         
                                                                                     
SETUP_DEPENDENCIES="gcc gcc-c++ patch readline readline-devel zlib zlib-devel \      
  libffi-devel openssl-devel make bzip2 autoconf automake libtool bison sqlite-devel"
                                                                                     
ssh $REMOTE_HOST "sudo yum install $SETUP_DEPENDENCIES"                              
```
Segunda etapa, setup do Ruby:
```
SETUP_RUBY="curl -sSL https://rvm.io/mpapis.asc | gpg2 --import - && \ 
  curl -sSL https://rvm.io/pkuczynski.asc | gpg2 --import - && \       
  curl -L get.rvm.io | bash -s stable && \                             
  source /home/ec2-user/.rvm/scripts/rvm && \                          
  rvm reload && \                                                      
  rvm install 2.7 && \                                                 
  rvm use 2.7 --default"                                               
                                                                       
ssh $REMOTE_HOST "$SETUP_RUBY"                                         
```
Agora, criamos as folders que não estão no Git:
```
APP_FOLDER=yata-web                             
                                                
ssh $REMOTE_HOST "mkdir -p $APP_FOLDER/tmp/pids"
ssh $REMOTE_HOST "mkdir -p $APP_FOLDER/db"      
```
Quarta etapa, copiamos os diretórios necessários para funcionar a aplicação:
```
scp -r app/ config/ bin/ lib/ systemd/ Gemfile Gemfile.lock Rakefile LICENSE README.md $REMOTE_HOST:~/$APP_FOLDER
```
Configurando as variáveis de ambiente:
```
ssh $REMOTE_HOST "echo \"export APP_PROTOCOL=http\" >> ~/.bashrc"                                        
ssh $REMOTE_HOST "echo \"export APP_HOST=ec2-35-180-55-68.eu-west-3.compute.amazonaws.com\" >> ~/.bashrc"
ssh $REMOTE_HOST "echo \"export APP_PORT=4242\" >> ~/.bashrc"                                            
```
Última etapa, configurando o systemd para ser o "watcher" do comando de start da nossa aplicação:
```
SETUP_SYSTEMD="sudo cp $APP_FOLDER/systemd/yata.service /etc/systemd/system/yata.service && \
  sudo systemctl enable yata && \                                                            
  sudo systemctl start yata"                                                                 
                                                                                             
ssh $REMOTE_HOST "$SETUP_SYSTEMD"                                                            
```
Sendo que, o arquivo `systemd/yata.service` deve ter o seguinte conteúdo:
```
[Unit]                                           
After=network.target                             
                                                 
[Service]                                        
Type=simple                                      
Restart=Always                                   
WorkingDirectory=/home/ec2-user/yata-web         
User=ec2-user                                    
ExecStart=/bin/bash -lc "bundle exec rake server"
                                                 
[Install]                                        
WantedBy=multi-user.target                       
```
Ao correr o comando `./deploy`, este deve terminar sem erros, pelo que também podemos entrar na máquina com SSH para confirmar que os arquivos estão lá.  

Finalizando, ao abrirmos o navegador e acessarmos `http://ec2-35-180-55-68.eu-west-3.compute.amazonaws.com:4242` (lembrando que nosso server está na porta 4242), a aplicação deve funcionar com sucesso!

## Conclusão
Esta sessão foi bastante densa, mas muito importante para colocarmos nossa aplicação em produção. Abordamos temas cruciais para, em sessões futuras, podermos migrar nossa infra-estrutura para um formato ainda mais profissional. 


