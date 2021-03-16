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

Este trabalho de "obfuscação" é método antigo na área de computação, que tem raízes em conceitos matemáticos e provas bem definidas que ajudam a criar formas de embaralhar a informação, tornando-a _difícil_ de reverter ao conteúdo original. A este tipo de método para "embaralhar informação", chamamos de _criptografia_.

### Passwords nunca devem ser armazenadas no formato texto original
Repitindo: NUNCA, jamais, devemos armazenar passwords no formato original, mais conhecido como "plain text", ou _texto simples_.

Entretanto, utilizar criptografia para armazenar passwords, embora possa ser melhor que no formato original, pode ser um problema caso a _chave_ para decodificar seja também descoberta no ataque. Uma alternativa melhor é [fazer o hashing da password](https://www.maketecheasier.com/password-hashing-encryption/), utilizando algoritmos como [bcrypt](https://en.wikipedia.org/wiki/Bcrypt).

### Password hashing em Ruby
Graças à maturidade do ecossistema Ruby, podemos adicionar a gem [bcrypt-ruby](https://github.com/codahale/bcrypt-ruby) que tem boa frequência de uso e manutenção da comunidade. Seu uso é muito simples:
```
require 'bcrypt'

password = 'admin123'
encrypted_hash = BCrypt::Password.create(password)

encrypted_hash == 'admin123' # false
BCrypt::Password.new(encrypted_hash) == 'admin123' # true
```
A vantagem no uso de `password hashing` é que não precisamos de ter uma _chave_ para decriptar, sendo a hash uma função de apenas _um caminho_. A verificação da password consiste em criar outra hash e fazer a comparação de hashes, exigindo alto poder computacional para que uma pessoa hacker possa descobrir o valor original.

Temos, portanto, uma forma profissional de guardar as passwords no `txt` de nossa aplicação. 

Começando, como sempre, pelo TESTE:
```
def test_post_register_success                                                                      
  FileUtils.rm('./db/users.txt')                                                                    
                                                                                                    
  server.puts(prepare_request("POST /register",                                                     
                              "Content-Length: 66",                                                 
                              "email=test@acme.com&password=pass123&password_confirmation=pass123"))
                                                                                                    
  assert remove_cr(response).match(/HTTP\/1\.1 301.*?/)                                             
                                                                                                    
  row = File.read('./db/users.txt').split("\n").first                                                             
  _, password = row.split(';')

  assert_not_equal 'pass123', password <------------- Deve ser diferente, pois tem de ser armazenada no formato "obfuscado" (hash)
  assert_equal 'pass123', BCrypt::Password.new(password) <------- A comparação com hash deve ser igual!
end
```
Com este teste, podemos implementar a lógica de hashing da password. Mas em que área do código deveria estar esta lógica? No `UsersRepository`, que armazena email|pass no `txt`? Ou na `RegisterAction`?

Se colocarmos no _Repository_, estamos dando a este componente, além da responsabilidade de _armazenar dados_ que é a padrão, mais uma responsabilidade, que é _fazer o hashing da password_. 

Lembrando do [SRP](https://en.wikipedia.org/wiki/Single-responsibility_principle), isto fará que, ao mudarmos a lógica de hashing, temos de alterar código do Repositorio. Por enquanto, esta lógica parece boa candidata a estar na `Action`, que é o componente responsável por lidar com regras mais específicas do negócio.
```
class RegisterAction < BaseAction                       
  def initialize(email, password, password_confirmation)
    @user = User.new(                                   
      email: email,                                     
      password: BCrypt::Password.create(password)       
    )                                                   
                                                        
    @password_confirmation = password_confirmation      
    @users_repository = UsersRepository.new             
  end                                                   
                                                        
  def result                                            
    validate_password_match!                            
    validate_uniqueness_of_email!                       
                                                        
    @users_repository.create_user(@user)                
  end                                                   
end
```
Com isto, o `Repository` continua com sua responsabilidade inicial, deixando _centralizado_ na `Action` este "trabalho" de obfuscar a password.

### Como fica o Login
Ao guardadmos a versão hashed da password, nosso componente `LoginAction`, que até então faz comparação entre _duas strings simples_, deixa de funcionar, pelo que temos então de fazer uma pequena mudança para que a comparação seja entre hashes:
```
class LoginAction < BaseAction                       
  def initialize(email, password)                    
    @email = email                                   
    @password = password                             
                                                     
    @users_repository = UsersRepository.new          
  end                                                
                                                     
  def result                                         
    user = @users_repository.find_by_email(@email)   
    return unless user                               
                                                     
    password_match?(user.password) ? user.email : nil  <---------------- aqui
  end                                                
                                                     
  private                                            
                                                     
  def password_match?(password_hash)                 
    BCrypt::Password.new(password_hash) == @password 
  end                                                
end                                                  
```

## Conclusão
Nesta sessão vimos como deixar a aplicação mais segura, guardando uma versão "hashed" das passwords, evitando que futuros ataques possam, com facilidade, descobrir seus valores originais. 