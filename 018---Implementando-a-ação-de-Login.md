Vamos analisar o formulário de login e seu comportamento:
```
<form action="/login" method="POST">                    
  <label for="email">Email</label>                      
  <input type="email" name="email" />                   
                                                        
  <label for="password" name="password">Password</label>
  <input type="password" name="password" />             
                                                        
  <input type="submit" value="Entrar" />                
</form>                                                                                                
```
Supondo que a pessoa preencheu email com `test@acme.com` e password `pass123`, quando pressiona o botão `input:submit` "Entrar", o navegador realiza o seguinte fluxo:

- Identifica a ação a ser realizada em `form -> action="/login"`
- Identifica o método/verbo HTTP em `form -> method="POST"`
- Prepara o body do request a partir dos _valores dos inputs_: `input -> name="email"` e `input -> name="password"`

Com isto, o navegador faz um pedido HTTP ao servidor através do endereço atual do site, neste caso, `http://localhost:4242`:
```
----> Server: http://localhost:4242
----> Request HTTP:

POTS /login HTTP/1.1\r\n
Content-Length: 36\r\n
\r\n
email=test@acme.com&password=pass123
```

 