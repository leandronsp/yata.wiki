Até agora, tivemos que sempre acessar a app através da porta `4242`, definição que se encontra no start do `TCPServer` em `./bin/server`. Mas para um cliente, "ver" a porta explícita na URL (`http://yata42.online:4242`) não parece profissional. Por outro lado, também sabemos que, conforme [vimos ainda nas primeiras sessões](https://github.com/leandronsp/yata/wiki/001---TCP-Server-em-Ruby), é sempre necessário definirmos a porta no socket TCP.

Uma boa solução seria, ao digitarmos `http://yata42.online`, que a porta fosse "omitida" e que o servidor soubesse qual porta queremos acessar.

Esta porta existe. **É a porta 80**.

### Iniciar server na porta 80
Poderíamos, então, modificar nosso TCPServer para iniciar nesta porta:
```
socket = TCPServer.new(80)
...
```
Mas não é uma boa prática, pois teríamos que lidar com diversas especifidades da porta 80 uma vez que, sendo a porta "padrão" para aplicações web, é exposta a diversos tipos de ataques e desafios de networking.

### Reverse Proxy na frente
Melhor opção é o _appserver_ estar em outra porta (ex. 4242, 3000, 5000, etc), e colocarmos _outro servidor web_ capaz de atender os pedidos na porta 80. A vantagem é que esse **outro** server pode lidar com vários desafios, tais como:

- distribuir carga para nossa aplicação. Deste modo, poderíamos ter várias "instâncias" da nossa aplicação web em diferentes portas
- diminuir o tamanho do conteúdo enviado pelo servidor, deste modo poupando espaço no storage dos navegadores dos clientes
- verificar que as mensagens chegam em formato seguro (criptografado)
- entre diversas outras funcionalidades que nos poupariam muito tempo de desenvolvimento

A este tipo de "web server especial que fica na frente de outro", chamamos de [Reverse Proxy](https://en.wikipedia.org/wiki/Reverse_proxy). Os proxy servers mais utilizados são: [HA Proxy](http://www.haproxy.org), [NGINX](http://nginx.org) e [Apache HTTP Server](https://httpd.apache.org). Neste projeto, **vamos utilizar o NGINX** por ser gratuito, muito consistente e bem mantido pela comunidade e empresas.

### Configurando a aplicação no NGINX
[Após instalar o NGINX](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/) no mesmo servidor de nossa aplicação, vamos adicionar o a configuração do "site NGINX":

`etc/nginx/conf.d/yata.conf`
```
server {
  listen 80; 
  server_name yata42.online;
  location / {
    proxy_pass http://127.0.0.1:4242; <---- aqui o NGINX faz o proxy e encaminhamento do request para a porta onde está a aplicação
  }
}
```
Reiniciamos o NGINX com `sudo service nginx restart` e pronto, já conseguimos acessar a aplicação (`http://yata42.online`) de uma forma muito mais profissional!