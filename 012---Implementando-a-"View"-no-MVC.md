[Na sessão anterior](https://github.com/leandronsp/yata/wiki/011----Introdução-à-arquitetura-MVC) implementamos o padrão `MVC`, entretanto apenas com o _Controller_ e _Model_. Nesta, vamos implementar a `View`. 

Por View, podemos pensar num componente que é responsável por representar a visualização da informação, independente da nomenclatura. 

Com isto, podemos escrever um teste para nosso _Controller_ em que verificamos que a informação do _Model_ foi enviada para a _View_. 
```
def test_create                                                                  
  action_spy = Spy.on(CreateEmailAction, :call)                                  
  view_spy = Spy.on(EmailsViewModel, :render_create).and_call_through            
                                                                                 
  controller = EmailsController.new('test@acme.com')                             
  view_content = controller.create                                               
                                                                                 
  assert action_spy.has_been_called?                                             
  assert view_spy.has_been_called?                                               
  assert_equal "CRIADO\nEmail <test@acme.com> guardado com sucesso", view_content
end                                                                              
```
O teste falha pois ainda não criamos a View. No _Controller_, delegamos a responsabilidade de representar a informação para uma classe chamada `EmailsViewModel`:
```
def create                                    
  CreateEmailAction.call(@email)              
                                              
  EmailsViewModel.render_create(email: @email)
end                                           
```
E, por fim, implementamos o `EmailsViewModel`:
```
class EmailsViewModel                                       
  def self.render_create(params = {})                       
    "CRIADO\nEmail <#{params[:email]}> guardado com sucesso"
  end                                                                                                              
end                                                         
```
Corremos os testes e:
```
11 tests, 16 assertions, 0 failures, 0 errors, 0 pendings, 0 omissions, 0 notifications
100% passed
```
## Conclusão
Nesta sessão, vimos como implementar o padrão _View_ no MVC. Mais detalhes podem ser conferidos [no Pull Request](https://github.com/leandronsp/yata/pull/14/files).