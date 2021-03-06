Neste momento, nosso servidor consegue atender a dois tipos de pedidos:

- `GUARDAR email`
- `GET email`

Entretanto, na regra de negócio do server, que é a parte mais importante da nossa aplicação, nada acontece:
```
if first_line == "GUARDAR email\n"                          
  email = second_line.chomp                                 
  response = "CRIADO\nEmail <#{email}> guardado com sucesso"
  client.puts response                                      
...
```
Ou seja, o servidor resopnde que foi guardado com sucesso, quando na verdade nada aconteceu. Temos então, que guardar o email de alguma forma. Precisamos, portanto, _persistir_ o email.

Nos computadores, a informação é persistida utilizando formas de _escrevê-la_ em dispositivos de armazenamento, tais como HD ou SSD. Com um TCP server, isto não é diferente. Sabendo que a informação será persistida no dispositivo de armazenamento (SSD), podemos concluir que os dados são então gravados em arquivos. Não importa a ferramenta escolhida, a informação sempre estará, ao fim das contas, persistida em um ou mais arquivos no dispositivo. 

### Ferramentas de persistência
As ferramentas mais comum para persistência são os "Sistemas gerenciadores de banco de dados" (SGBD), ou simplesmente "Bancos de dados". 

Exemplos: MS-ACCESS, MySQL, PostgreSQL, Oracle, SQLServer, MongoDB, etc

Existem diversas característias que diferenciam um SGBD de outro, mas por enquanto não será tema para esta sessão.

Para simplificar nossa sessão, inicialmente não iremos utilizar SGBD's, mas vamos escrever (e ler) nossos dados diretamente em arquivos, manipulando-os diretamente com código Ruby. A [API de manipulação de arquivos do Ruby](https://ruby-doc.org/core-2.5.0/File.html) é muito completa e permite mainpular aquivos com poucas linhas de código. 

## Testando o `GUARDAR email`
Vamos ao nosso teste `test_save_email`. Precisamos, além de testar que a mensagem de reposta é a correta, garantir que o email foi escrito em arquivo no servidor. Como podemos representar isto em teste?

Uma alternativa seria, a partir do nosso teste, termos a capacidade de ler a partir do arquivo em que o servidor escreveu o email. Ao escrever o teste, então, nossa `assertion` pode inicialmente verificar a _quantidade_ de emails no arquivo, sendo neste nosso teste, _1_:
```
def test_save_email                                                            
  server.puts "GUARDAR email\ntest@acme.com"                                   
                                                                               
  assert_equal "CRIADO\nEmail <test@acme.com> guardado com sucesso\n", response
  
  # Lê todo o conteúdo do arquivo em db/emails.txt                                                                             
  content = File.read('./db/emails.txt')          

  # Cada linha no arquivo termina com o caracter "\n".
  # O método split divide todo o conteúdo a partir de um determinado separador (neste caso, "\n"), e
  #   retorna um array com o conteúdo "splitted"                            
  emails = content.split("\n")                                                 
                                                                               
  assert_equal 1, emails.size                                                  
end                                                                            
```
Ao correr o teste, obviamente temos uma falha, que é até esperada:
```
Errno::ENOENT: No such file or directory @ rb_sysopen - ./db/emails.txt
```
Vamos então criar o arquivo, que neste momento representa nosso "banco de dados":
```
mkdir db
touch db/emails.txt
```
Corremos o teste novamente e:
```
<1> expected but was
<0>
Failure: test_save_email(ServerTest)
```
O teste espera que o `size` do array computado seja `1`, mas o resultado foi `0`. Vamos então implementar esta lógica no servidor. Devemos escrever no arquivo antes do servidor enviar a resposta. 

`app/server.rb`
```
...
if first_line == "GUARDAR email\n"                          
  email = second_line.chomp   

  # Escreve o email no banco de dados                              
  File.write('./db/emails.txt', email)                      

  response = "CRIADO\nEmail <#{email}> guardado com sucesso"
  client.puts response                                      
elsif first_line == "GET email\n"                           
...
```
Reiniciamos o server, corremos os testes e todos passam! 

Para sermos ainda mais exigentes, podemos testar que o email se trata do mesmo email do teste:
```
...
assert_equal 1, emails.size
assert_equal 'test@acme.com', emails[0]
...
```
All tests passed!

## Testando o `GET email`
A lógica para testar o `GET ` é ligeiramente diferente do `GUARDAR`. Queremos garantir que o servidor seja capaz de _ler_ o email que está persistido no arquivo.

O teste `test_get_email` já cobre um cenário bastante razoável, pois podemos assumir que se o servidor _respondeu_ com o email, conseguiu ler a partir do arquivo. 

Mas sabemos que não é isto que está acontecendo no servidor:
```
elsif first_line == "GET email\n"
  email = second_line.chomp      
  response = "OK\n#{email}"      
  client.puts response           
end                              
```
O servidor, sem verificar nada, responde o próprio email que o cliente pediu, sem consultar o arquivo.  Vamos então modificar isto, com a seguinte lógica:

- servidor lê o conteúdo do arquivo
- para cada email no arquivo, compara com o email que o cliente pediu
- se encontrar o email do cliente no arquivo, responde `"OK\n#{email}"`
```
...
elsif first_line == "GET email\n"       
  email = second_line.chomp             
                                        
  content = File.read('./db/emails.txt')
  emails = content.split("\n")          
                                        
  if emails.include?(email)             
    response = "OK\n#{email}"           
  end                                   
                                        
  client.puts response                  
end                                     
...
```
Nosso teste continua passando! 

Agora, o que acontece se o cliente pedir um email que não existe no arquivo? Poderíamos estabelecer o requisito onde, para um email não encontrado, o servidor responde `NotFound` ao cliente. Podemos escrever o seguinte teste:
```
def test_get_email_not_found                
  server.puts "GET email\nsomeemail@acme.com"
                                            
  assert_equal "NotFound\n", response         
end                                         
```
Ao rodar o teste:
```
<"NotFound\n"> expected but was
<"\n">
Failure: test_get_email_not_found(ServerTest)
```
Isto significa que a resposta foi vazia ao invés de `NotFound`. Modificando a lógica:
```
...
if emails.include?(email)  
  response = "OK\n#{email}"
else                       
  response = "NotFound\n"  
end                        
...
```
Reiniciamos o server, rodamos os testes e:
```
3 tests, 5 assertions, 0 failures, 0 errors, 0 pendings, 0 omissions, 0 notifications
100% passed
```
YAY!

### Refactoring
A regra de negócio no nosso servidor já está ficando complexa. A escrita/leitura de arquivos pode ser extraída para métodos à parte (os métodos devem ficar antes do início do loop):
```
...
def save_to_db(email)                   
  File.write('./db/emails.txt', email)  
end                                     
                                        
def exist_in_db?(email)                 
  content = File.read('./db/emails.txt')
  emails = content.split("\n")          
                                        
  emails.include?(email)                
end                                     

loop do
...
```
Agora, dentro do loop, nosso código fica um pouco mais clean:
```
...
if first_line == "GUARDAR email\n"                          
  email = second_line.chomp                                 
                                                            
  save_to_db(email)                                         
                                                            
  response = "CRIADO\nEmail <#{email}> guardado com sucesso"
  client.puts response                                      
elsif first_line == "GET email\n"                           
  email = second_line.chomp                                 
                                                            
  if exist_in_db?(email)                                    
    response = "OK\n#{email}"                               
  else                                                      
    response = "NotFound\n"                                 
  end                                                       
                                                            
  client.puts response                                      
end
...                                                         
```
Reiniciar, rodar os testes, e confirmar que todos passam. 

## Conclusão
Nesta sessão implementamos no nosso servidor a capacidade de persistir e ler informações a partir de um arquivo. Nas próximas, vamos explorar padrões arquiteturais para uma melhor organização do nosso código.



