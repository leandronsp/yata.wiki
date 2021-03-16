Nesta sessão vamos implementar o formulário de registro, seguindo a estrutura já criada para o Login. 

### Especificações mínimas

- Na página de Login, deve haver um link para o Registro (criar nova conta)
- Na página de Registro, deve haver um link para o Login
- Não é permitido criar conta com email já existente
- O formulário de Registro deve ter os campos: email, password e confirmação de password
- Não é permitiro criar conta caso a confirmação de password seja diferente da password (deve haver um match)
- Caso a conta seja criada com sucesso, o navegador deve ser redirecionado para a página de login de modo a efetuar o login normalmente

Com isto, podemos começar pelo teste `e2e`. 

### Formulário
```
def test_register                                      
  server.puts(prepare_request("GET /register"))        
                                                       
  assert remove_cr(response).match(/HTTP\/1\.1 200.*?/)
end                                                    

# Controller
class LoginController < BaseController                           
  def show                                                       
    body = LoginViewModel.show                                   
                                                                 
    render status: 200, body: body, 'Content-Type' => 'text/html'
  end                                                            
end

# class LoginViewModel                        
  def self.show                             
    File.read('./app/views/login/form.html')
  end                                       
end                                         

# ----> Vamos omitir o HTML
```
Temos o formulário já pronto. Agora, precisamos implementar o `POST /register` para quando o formulário for submetido:
```
def test_post_register_success                                                                      
  FileUtils.rm('./db/users.txt')                                                                    
                                                                                                    
  server.puts(prepare_request("POST /register",                                                     
                              "Content-Length: 66",                                                 
                              "email=test@acme.com&password=pass123&password_confirmation=pass123"))
                                                                                                    
                                                                                                    
  assert remove_cr(response).match(/HTTP\/1\.1 301.*?/)                                             
                                                                                                    
  content = File.read('./db/users.txt')                                                             
  assert_equal 1, content.split("\n").size                                                          
end                                                                                                 

# Controller
def create                                                         
  begin                                                            
    RegisterAction.call(params[:email],                            
                        params[:password],                         
                        params[:password_confirmation])            
                                                                   
    render status: 301, 'Location' => 'http://localhost:4242/login'
  rescue PasswordNotMatchError                                     
    render status: 401, body: 'Password do not match'              
  rescue EmailAlreadyTakenError                                    
    render status: 401, body: 'Email already taken'                
  end                                                              
end                                                                                                                                      
```
Até aqui, criar o controller tem sido bem parecido com o que estamos acostumados. Próximo passo é criarmos a `Action`, que é onde vai estar nossa _regra de negócio_:
```
class RegisterAction < BaseAction                       
  def initialize(email, password, password_confirmation)
    @user = User.new(email: email, password: password)  
    @password_confirmation = password_confirmation      
                                                        
    @users_repository = UsersRepository.new             
  end                                                   
                                                        
  def result                                            
    validate_password_match!                            
    validate_uniqueness_of_email!                       
                                                        
    @users_repository.create_user(@user)                
  end                                                   
                                                        
  private                                               
                                                        
  def validate_password_match!                          
    return if @user.password == @password_confirmation  
                                                        
    raise PasswordNotMatchError                         
  end                                                   
                                                        
  def validate_uniqueness_of_email!                     
    user = @users_repository.find_by_email(@user.email) 
    return unless user                                  
                                                        
    raise EmailAlreadyTakenError                        
  end                                                   
end                                                     
```
E o novo método no `UsersRepository`:
```
def create_user(user)                          
  File.open(@users_db, 'a') do |file|          
    file.puts("#{user.email};#{user.password}")
  end                                          
                                               
  user.email                                   
end                                            
```
Pronto! Com isto temos a funcionalidade de criar nova conta com validações básicas!

## Conclusão
Neste sessão criamos a funcionalidade de Registro ("Criar nova conta"), onde aproveitamos muito da estrutura previamente criada com MVC. No próximo passo, vamos adicionar segurança na aplicação.


