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
Testamos no navegador e vemos que, após o login, somos redirecionados para a home page! Podemos confirmar no devtools do Chrome:
```
Request URL: http://localhost:4242/login
Request Method: POST
Content-Type: application/x-www-form-urlencoded
Content-Length: 38
email: test@acme.com
password: pass123

---- Response ----
Status Code: 301 
Location: http://localhost:4242/
```
E é por causa do status `301` com `Location` header que o navegador faz um novo pedido para a homepage!

### Mas a home page não mostra informações do user
É verdade, ao sermos redirecionados para a home page, vemos apenas o link para Login, sem informações do user que está autenticado, por exemplo o email. 

Uma forma bem simples de resolver isto, seria o servidor colocar no `Location` um parâmetro na _query string_ da URL, sendo que, depois, na home page poderíamos verificar se o parâmetro foi enviado e, assim, renderizar o email na página. 

`LoginController`:
```
...
render status: 301, 'Location' => "http://localhost:4242/?email=#{email}"
...
```

`HomeController`:
```
...
body = HomeViewModel.show(params[:email])
render status: 200, body: body, 'Content-Type' => 'text/html'
```
E com uma ligeira modificação no `HomeViewModel`:
```
class HomeViewModel                                             
  def self.show(email = nil)                                    
    if email                                                    
      content = File.read('./app/views/home/authenticated.html')
      content.gsub("{{email}}", email)                          
    else                                                        
      File.read('./app/views/home/guest.html')                  
    end                                                         
  end                                                           
end

## authenticated.html
<p>{{email}}</p>
<a href="/">Home</a>

## guest.html
<a href="/login">Login</a>                                                             
```
Sendo o arquivo `guest` contendo o html com o link para login; e o arquivo `authenticated` contendo o html com o email da pessoa autenticada. 

Mas o quê acontece se clicarmos o "Home" estando "autenticados"? Somos novamente enviados para a homepage sem o email. Isto porque, entre _diferentes requests_, o servidor não _guarda estado_ do cliente, ou seja, não sabe que o cliente `já fez um pedido anteriormente`. É característica do funcionamento do TCP: as informações enviadas pela rede não são, por padrão, _lembradas entre diferentes pedidos. 

Sabemos que o navegador "conhece" o user, no sentido em que é uma aplicação instalada no computador da pessoa. E o servidor também "conhece" a pessoa, caso suas informações estejam persistidas em uma base de dados. Como fazer ambos trocarem informação em comum (por exemplo, email) entre diferentes requests?

Com isto, cria-se a necessidade de estabelecermos uma "Sessão" entre cliente (navegador) e servidor. Em outras palavras, o servidor precisa enviar um _header especial_ com a informação em comum (email do user, ou até mesmo um ID caso tenha), para que o navegador possa guardar esta informação e enviá-la _entre diferentes requests_ à aquele site. A este header especial chamamos `Cookie`. 

### HTTP Cookies
Com `Cookies`, um HTTP server pode enviar qualquer informação para que o HTTP client a envie de volta em futuros requests. É uma forma de dizer: "Hey cliente, toma aqui esta informação. Guarde-a bem, e me envie em futuros requests, pois irei precisar saber quem é esta pessoa que quer utilizar a plataforma". 

Sendo assim, o server consegue, sempre que haja um `Cookie` no request, verificar a informação contida e validar na base de dados. Este mecanismo permite que, em um site web, consigamos ver na página mensagens como "Olá João, seja bem-vindo de volta!".

Vamos analisar o fluxo com Cookies:
```
---- Submit de Login ----
POST /login
Content-Length: 39
email=test@acme.com&password=pass123

---- Response ----
Status: 301
Location: http://localhost:4242/
Set-Cookie: email=test@acme.com; path=/; HttpOnly
```
Com isto, o navegador pode realizar futuros requests com o `Cookie`, por exemplo:
```
GET /my-tasks
Cookie: email=test@acme.com
```
Do lado do servidor, esta rota, caso estivesse mapeada, iria extrair o email contido no `Cookie` e utilizá-lo para mostrar as _tasks do user test@acme.com_. 

Lembrando que, os _Cookies_ sempre ficam guardados no navegador do user, tendo este o poder total de apagá-los do navegador sempre que achar pertinente. Por isto, cabe a quem desenvolve software analisar que tipo de informação _vale a pena_ colocar dentro do Cookie. 

### Finalizando código
Vamos então ver como ficar a versão final do código:
```
# LoginControllerTest
...
assert response[:status] == 301                                                   
assert response[:headers]['Location'] == 'http://localhost:4242/'                 
assert response[:headers]['Set-Cookie'] == 'email=test@acme.com; path=/; HttpOnly'

# LoginController
...
render status: 301, 'Location' => 'http://localhost:4242/',           
                    'Set-Cookie' => "email=#{email}; path=/; HttpOnly"

# HomeController
...
body = HomeViewModel.show(cookie[:email])
```

## Conclusão
Esta sessão, embora um pouco densa, foi muito importante para verificarmos conceitos importantes para desenvolvimento web, tais como comportamento de formulário HTML, redirecionamento HTTP e partilha de informação entre diferentes requests com HTTP Cookies. 







                                                    

 