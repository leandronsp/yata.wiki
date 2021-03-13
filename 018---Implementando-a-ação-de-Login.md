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
Quando o botão `input:submit` "Entrar" é pressionado, o navegador realiza o seguinte fluxo:

- Avalia a ação a ser realizada em `form -> action="/login"`
- Identifica o método/verbo HTTP em `form -> method="POST"`
- Prepara o body do request a partir dos _valores dos inputs_: `input -> name="email"` e `input -> name="password"`
 