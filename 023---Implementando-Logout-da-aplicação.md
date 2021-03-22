Já vimos anteriormente [como funciona o Login](https://github.com/leandronsp/yata/wiki/018---Implementando-a-ação-de-Login), que basicamente é um response header chamado `Set-Cookie` enviado para o navegador, que o guarda no seu Cookie storage e utiliza-o em requests futuros para aquele _específico domínio_.

Sabemos que toda aplicação web decente possui mecanismo de "Logout", que significa _retirar o user da sessão para aquele site_. Se `Login` significa criar uma Cookie, `Logout`, portanto, significa _apagar_ a Cookie. Entretanto, não há maneira do servidor "apagar" a Cookie no navegador, uma vez que não exerce controle pois o navegador está do lado do cliente. 

A técnica utilizada para fazer isto é enviar uma nova Cookie com _data de expiração_. Ao colocarmos uma data de expiração já **ultrapassada**, o navegador vai entender que é preciso então _apagar_ a Cookie para *aquele domínio*.

**Nota**: _É sempre boa prática e importante, mesmo aquando do Login, enviarmos uma Cookie com data de expiração estipulada, garantindo assim uma segurança maior a quem utiliza a nossa aplicação. Ao expirar uma Cookie, o navegador apaga-a, portanto futuros requests que requerem autenticação irão levar a pessoa a ter que fazer Login novamente_.

