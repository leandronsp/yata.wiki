Já vimos anteriormente [como funciona o Login](https://github.com/leandronsp/yata/wiki/018---Implementando-a-ação-de-Login), que basicamente é um response header chamado `Set-Cookie` enviado para o navegador, que o guarda no seu Cookie storage e utiliza-o em requests futuros para aquele _específico domínio_.

Sabemos que toda aplicação web decente possui mecanismo de "Logout", que significa _retirar o user da sessão para aquele site_. Se `Login` significa criar uma Cookie, `Logout`, portanto, significa _apagar_ a Cookie. Entretanto, não há maneira do servidor "apagar" a Cookie no navegador, uma vez que não exerce controle pois o navegador está do lado do cliente. 

A técnica utilizada para fazer isto é enviar uma nova Cookie com _data de expiração_. Ao colocarmos uma data de expiração já **ultrapassada**, o navegador vai entender que é preciso então _apagar_ a Cookie para *aquele domínio*.

**Nota**: _É sempre boa prática e importante, mesmo aquando do Login, enviarmos uma Cookie com data de expiração estipulada, garantindo assim uma segurança maior a quem utiliza a nossa aplicação. Ao expirar uma Cookie, o navegador apaga-a, portanto futuros requests que requerem autenticação irão levar a pessoa a ter que fazer Login novamente_.

### Link para Logout
Se escolhermos por implementar um link comum:
```
<a href="/logout">Logout</a>
```
...o navegador irá fazer um `GET /logout`. O servidor até pode ser capaz de suportar este pedido e realizar o Logout, contudo o navegador vai ter o comportamento padrão de mudar a URL e _tentar entrar_ na "pagina" de `/logout`. 

Como não haverá a necessidade de existir esta página, pois o endpoint existe apenas para "notificar" o servidor da _intenção_ de Logout, então o método HTTP `GET` não será a melhor opção.

### HTTP POST
Assim como fazemos com Login (`POST /login`), podemos também optar por `POST /logout`, pois desta forma o navegador não tenta entrar numa página que não existe. A resposta do servidor deverá, portanto, ser `301` com Location para `/` e `Set-Cookie` com data de _expiração ultrapassada_.

Começamos por construir o "link" de Logout com uma técnica muito comum no HTML, que é criar um `form` com action `POST` e, dentro deste form, definir um `input=submit` que é o botão. Como nossa ideia é fazer com que a aparência seja de um link, podemos com [CSS](https://en.wikipedia.org/wiki/CSS) modificar o UI deste botão:
```
<style>
form.logout input {
  background: none;                       
  border: none;                           
  text-decoration: underline;             
  cursor: pointer;                        
  font-size: 15px;                        
  color: #777;                            
}                                         
</style>

<form class="logout" action="/logout" method="POST">
  <input type="submit" value="Logout" />            
</form>                                             
```
### CSS
CSS, que vem de "Cascading Style Sheets", é a tecnologia utilizada para descrever a apresentação de uma linguagem de marcação, no caso, **HTML**:

- HTML é uma linguagem de marcação para conteúdo hipertexto, que declara os elementos e seus tipos no documento
- CSS é uma linguagem de estilos, que define o formato da apresentação destes elementos HTML
- No navegador, o *documento* contém todo o HTML e CSS necessários para a renderização dos elementos

### Voltando para os testes
Agora que temos o request pronto para _Logout_, vamos escrever o teste necessário para o servidor:
```
def test_destroy_success                                                                                                   
  controller = LoginController.new(cookie: { email: 'test@acme.com' })                                                     
  response = controller.destroy                                                                                            
                                                                                                                           
  assert response[:status] == 301                                                                                          
  assert response[:headers]['Location'] == 'http://localhost:4242/'                                                        
  assert response[:headers]['Set-Cookie'] == 'email=test@acme.com; path=/; HttpOnly; Expires=Thu, 01 Jan 1970 00:00:00 GMT'
end                                                                                                                        
```
Adicionamos a rota no `routes.rb`:
```
'POST /logout'   => :post_logout_route

def post_logout_route                                        
  controller = LoginController.new(params: @request.params,  
                                   headers: @request.headers,
                                   cookie: @request.cookie)  
  controller.destroy                                         
end                                                          
```
E implementamos a action `destroy` no `LoginController`:
```
def destroy                                                                                                             
  render status: 301, 
    'Location' => "#{FULL_HOST}/",                                                                    
    'Set-Cookie' => "email=#{cookie[:email]}; path=/; HttpOnly; Expires=Thu, 01 Jan 1970 00:00:00 GMT"
end                                                                                                                     
```
Pronto! Com isto, temos implementada a ação de Logout na nossa aplicação.

## Conclusão
Nesta sessão vimos o funcionamento HTTP de uma ação de Logout e também uma breve introdução a _CSS_, que, em conjunto com HTML e Javascript, formam a tríade, o pilar da _World Wide Web_.


