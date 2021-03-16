Neste momento, estamos persistindo as informações em arquitos `txt`. Independentemente do formato de persistência, vamos reparar como as informações estão sendo persistidas:

`db/users.txt`
```
email;password
test@acme.com;admin123
another@user.com;pass123
```
### A Internet é pública
Sabendo que nossa aplicação web está eventualmente hospedada em algum servidor na `Internet`, e que a Internet é uma rede _global_ de computadores, ataques virtuais acontecem a todo momento, pelo que o servidor contendo nossa aplicação e base de dados corre risco, mesmo que diminuído _se fizermos um trabalho bem feito_, de ter as informações roubadas no ataque.

Em outras palavras, _qualquer aplicação na internet_, sendo [grande](https://en.wikipedia.org/wiki/2012_LinkedIn_hack) ou pequena, vai eventuamente ser alvo de ataque, correndo portanto risco de ter seus dados roubados. 

O quê aconteceria caso nosso `txt` fosse roubado? Todas as passwords estariam comprometidas, _no formato original_, o que seria uma falha gravíssima de segurança. Qualquer pessoa que tivesse acesso ao `txt` poderia entrar em todas as contas dos users da nossa plataforma. Nada profissional de nossa parte.

### Como evitar ataques?
Geralmente, um bom trabalho de operações e segurança de sistemas é requisito mínimo em qualquer projeto de software. No entanto, falhas podem acontecer, o que nos coloca como responsabilidade de "obfuscar" as informações contidas na base de dados, principalmente informações pessoais e críticas como `passwords`. 

Este trabalho de "obfuscação" é método antigo na área de computação, que tem raízes em conceitos matemáticos e provas bem definidas que ajudam a criar formas de embaralhar a informação, tornando-a _difícil_ de reverter ao conteúdo original. A este tipo de método chamamos de _criptografia_.

### Passwords nunca devem ser armazenadas no formato texto original
Repitindo: NUNCA, jamais, devemos armazenar passwords no formato original, mais conhecido como "plain text", ou _texto simples_.