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
Primeiramente, precisamos utilizar uma ferramenta que "solicita" a uma [entidade certificadora](https://en.wikipedia.org/wiki/Certificate_authority) o certificado TLS para o domínio da aplicação, neste caso, `yata42.online`. Uma entidade bastante confiável e reconhecida por praticamente todos os navegadores web, é a [Let's Encrypt](https://letsencrypt.org). 
