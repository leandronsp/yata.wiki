Neste momento, estamos utilizando um domínio padrão fornecido pela AWS EC2:
```
ec2-35-180-117-216.eu-west-3.compute.amazonaws.com
```
Entretanto, a cada vez que uma instância é criada, o provider associa um novo IP público, que é utilizado para construir este domínio. Portanto, não é um domínio muito útil a longo prazo, pelo que devemos associar o nosso próprio domínio para o IP público da aplicação, através de um _sistema de domínios_, chamado [Domain Name System](https://en.wikipedia.org/wiki/Domain_Name_System) (DNS).

### Registro de DNS
Sempre que quisermos _registrar um domínio_ na internet, temos de fazê-lo através de [Domain Name Registrars](https://en.wikipedia.org/wiki/Domain_name_registrar), que são empresas responsáveis por associar pessoas/empresas a **domínios** nas mais variadas geografias do planeta.

A AWS oferece um serviço chamado [Route 53](https://aws.amazon.com/route53/) que permite a gestão de domínios bem como também o registro. Há muitas outras alternativas, dentre elas [Hover](http://hover.com) e [Cloudflare](https://cloudflare.com).

### DNS Records
Uma vez registrado o domínio, podemos adicionar no próprio serviço os "DNS records", que fazem parte de uma tabela de associação do domínio principal e dos subdomínios no DNS para endereços IP's públicos. 

No caso da nossa aplicação, neste momento registramos o domínio no Hover e definimos os NameServers no Cloudflare. Portanto, na configuração de DNS Records do Cloudflare, vamos criar um record `A` associando o IP público da instância no EC2:
```
Record Type: A          <------ Específico para IP's 
Name: yata42.online
Value: <ip-publico-da-instancia-no-ec2>
```
_Para sabermos o IP público, basta vermos na Console Web ou através do CLI `aws ec2 describe-instances`_. 

Os nameservers podem demorar até 72 horas para propagar a associação em todo o sistema global de internet. Porém, no Cloudflare este tempo de espera é bastante reduzido, durando muitas vezes apenas alguns minutos.

Uma vez propagado, o domínio já vai apontar para o IP da nossa instância, pelo que para acessarmos a aplicação pelo navegador, basta entrar em `http://yata42.online:4242` (_não esquecendo da porta onde está nosso web server!_)

