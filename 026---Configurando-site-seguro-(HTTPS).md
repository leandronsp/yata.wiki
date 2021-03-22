[Neste momento](https://github.com/leandronsp/yata/wiki/025---Servindo-a-aplicação-na-porta-80-com-NGINX), já temos nossa app disponível em http://yata42.online com um NGINX proxy (porta 80) na frente da nossa aplicação (porta 4242).

Mas a conexão HTTP na porta 80 não é segura, pois _todos os dados enviados no request e response não são criptografados_. Portanto, é péssima ideia submetermos informações sensíveis como email, password, endereço e cartão de crédito em apps que não estão sendo servidas no **modo seguro**. Na eventualidade de ter "algum hacker" no meio da conexão (isto acontece a todo momento e com todos, acredite!), este "[man-in-the-middle](https://en.wikipedia.org/wiki/Man-in-the-middle_attack)" vai ter acesso a todas as informações originais. 

Péssimo. Lamentável. Situação horrível que não queremos que aconteça conosco nem com nossos clientes.

### Criptografar a informação
Conforme foi explicado [na sessão de "Segurança das Passwords"](https://github.com/leandronsp/yata/wiki/020---Segurança-nas-Passwords), nosso trabalho enquanto pessoas que desenvolvem para a internet é, acima de tudo, dificultar a vida dos hackers através de mecanismos de segurança.

Para que as informações trafeguem entre navegados e servidor web através do protocolo HTTP, é necessário que sejam compartimentadas num "envelope" que só pode ser aberto pelo navegador ou pelo servidor, sendo os _atores_ responsávels neste "acordo entre as 2 partes". A este acordo, chamamos de [Transport Layer Security](https://en.wikipedia.org/wiki/Transport_Layer_Security), ou TLS. 

### TLS
No TLS, são estabelecidas regras de criptografia das mensagens, sendo assim definido que servidor web terá uma "chave" pública e navegador terá uma "chave" privada. Somente com estas chaves é possível abrir/fechar o envelope com a mensagem. 

A este par de chaves, damos o nome de [certificado TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security#Digital_certificates).

### HTTP com TLS (HTTPS)
Com TLS, damos portanto abertura para que a mensagem no HTTP seja enviada juntamente com TLS, termo também conhecido como "HTTP over TLS". Contudo, como sabemos que a porta 80 é especial para HTTP "puro", precisamos de outra porta para receber conexões com TLS. Sem mencionar que, assim como na porta 80, queremos que o domínio _omita o número da porta_, facilitando assim a compreensão da URL sem especificar o número da porta.

Esta porta "especial com TLS" está reservada com o número 443.
```
O que queremos (conexão NÃO segura):
http://yata42.online <--- nao precisamos colocar o número 80

O que queremos (conexão segura):
http_com_tls://yata42.online <--- nao precisamos colocar o número 443
```
Vamos reparar ali no prefixo "http_com_tls". Isto já foi solucionado, e leva com o prefixo "https":
```
https://yata42.online <---- porta 443
http://yata42.online  <---- porta 80
```
### Decriptando mensagens HTTPS (TLS Termination)
Para que nosso app server seja capaz de "abrir" a mensagem HTTPS, teríamos que desenvolver código para:

- instalar o certificado TLS do domínio no servidor
- decriptar a mensagem do client

Esta tarefa já foi bem resolvida. E, por sorte nossa, o NGINX tem suporte a isto. Definimos então o cenário para _terminar o TLS_:

- navegador cria o envelope com a chave e envia mensagem através do HTTP
- (hacker até pode ver a mensagem mas vai estar toda embaralhada)
- a mensagem chega no NGINX na porta 443
- NGINX utiliza o certificado TLS previamente instalado para decriptar a mensagem
- NGINX envia a mensagem para o nosso app webserver (na porta 80, 4242, 5000, onde quer que nosso app esteja)

Assim, não precisamos nos preocupar, deixando esta função de **terminar o TLS** apenas no NGINX. Este tipo de técnica chama-se [TLS Termination](https://en.wikipedia.org/wiki/TLS_termination_proxy).

### Configurando HTTPS para a aplicação no NGINX
Primeiramente, precisamos utilizar uma ferramenta que "solicita" a uma [entidade certificadora](https://en.wikipedia.org/wiki/Certificate_authority) o certificado TLS para o domínio da aplicação, neste caso, `yata42.online`. 

Uma entidade bastante confiável e reconhecida por praticamente todos os navegadores web, é a [Let's Encrypt](https://letsencrypt.org). Podemos soliticar certificados gratuitamente, desde que sejamos os proprietários do domínio em questão. Como temos os `DNS Records` apontando para o IP da nossa instância, se solicitarmos o certificado a partir deste IP teremos o certificado pois o Let's Encrypt irá _reconhecer_ que somos os detentores. 

### Let's Encrypt API / Certbot
O Let's Encrypt disponibiliza uma API HTTP onde podemos fazer os devidos pedidos, entretanto há uma ferramenta bastante difundidade na comunidade Linux que é o [Certbot](https://certbot.eff.org). O Certbot faz os pedidos ao Let's Encrypt e também cuida da gestão de renovação dos certificados sempre que for necessário. Tudo isto automatizado diretamente do nosso servidor.  

Vamos então, instalar o certbot manager com plugin para o NGINX:
```
sudo yum install certbot certbot-nginx
```
Agora, solicitamos o certificado TLS para `yata42.online` junto à entidade Let's Encrypt:
```
sudo certbot certonly --nginx -d yata42.online
```
A entidade irá validar a propriedade do domínio e, em caso de sucesso, irá emitir um certificado em `/etc/letsencrypt/live/yata42.online/fullchain.pem`

Por último, vamos atualizar nosso site NGINX para que este saiba atender a pedidos na porta 443 com o certificado TLS:

`/etc/nginx/conf.d/yata.conf`
```
server {
  listen 443 ssl;
  server_name yata42.online;
  ssl_certificate /etc/letsencrypt/live/yata42.online/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/yata42.online/privkey.pem;
  include /etc/letsencrypt/options-ssl-nginx.conf;
  ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

  location / {
    proxy_pass http://127.0.0.1:4242;
    proxy_set_header X-Forwarded-Host yata42.online;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
  }
}

server {
  listen 80;
  server_name yata42.online;
  return 301 https://$host$request_uri;
}
```
Reiniciamos o NGINX e _voilà_! Temos nosso site super seguro com HTTPS: https://yata42.online. Inclusive, nesta configuração está o redirecionamento (301) de pedidos HTTP para HTTPS, e desta forma nenhum user conseguirá acessar de forma não-segura, mesmo que digite "http" no nevagedor.

