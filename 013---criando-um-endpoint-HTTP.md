Neste momento, nosso TCP server consegue atender a um formato de mensagem muito específico, criado por nós:
```
GUARDAR email\n
test@example.com

GET email\n
test@example.com
```
E responde também em um formato específico:
```
CRIADO\n
Email <test@example.com> guardado com sucesso
```
Entretanto, como podemos representar novos tipos de mensagens? E se quiseremos pedir mais informações no _request_? Para informações que tem alguma relação, como por exemplo `pets de um determinado user`, como isto poderia ser representado?

Poderíamos continuar melhorando nosso formato, mas à medida que mais pessoas que desenvolvem fossem trabalhar no código do nosso servidor, estas mesmas teriam de aprender o formato criado por nós, o que seria improdutivo. 

Não precisamos reinventar a roda, já existe um protocolo chamado "Hypertext Transfer Protocol", ou [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol).