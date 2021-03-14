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
No servidor, então, podemos começar pelo teste do _controller_:
```
def test_create_success  
  # Esperamos que o componente LoginAction seja executado com a lógica para validação do email e password                                                           
  action_spy = Spy.on(LoginAction, :call).and_return('test@acme.com')                              
                                      
  # O controller recebe os parâmetros email e password                                              
  controller = LoginController.new(params: { email: 'test@acme.com',                 
                                             password: 'pass123' })                 
  response = controller.create                                                      
                                                                                    
  assert action_spy.has_been_called?                                                
                                                                                  
  assert response[:status] == 200
end                                                                                 
```      
Agora implementamos o _create_ no `LoginController`:
```
...
def create                                                                
  email = LoginAction.call(params[:email], params[:password])             
                                                                          
  if email                                                                
    render status: 201  <----- Se o email e password fazem match, retorna HTTP status 201 (Created)
  else                                                                    
    render status: 401  <----- Se o email e password NÃO fazem match, retorna HTTP status 401 (Unauthorized)                                                    
  end                                                                     
end                                                                       
...
```   
Até aqui, nosso controller devolve apenas o status. Quando o navegador receber o status como retorno, o que acontece?  

Na verdade nada acontece. O navegador continua na página atual e não dá feedback algum ao user. 

### Redirecionando o navegador para a homepage após Login
Um comportamento muito comum em componentes de _Login_ é:

- A pessoa submete o formulário com email e password
- O servidor faz validação (tenta fazer match do email e password)
- Em caso de sucesso, avisa (redireciona) o navegador para que este faça um novo pedido a uma outra página, neste caso a _homepage_ `/`.

Para que o redirecionamento funcione, precisamos instruir o navegador retornando o HTTP status `301`, que significa "Moved Permanently". Contudo, para que o navegador saiba para qual _endereço_ deve ser feito o redirecionamento, temos de informar o `Location` no response header. Vamos modificar o teste:
```
...
assert response[:status] == 301                                                   
assert response[:headers]['Location'] == 'http://localhost:4242/' <----- Instrui o client a fazer um novo pedido em "/"                  
...
```
E o controller:
```
...
render status: 301, 'Location' => 'http://localhost:4242/'
...
```


                                                    

 