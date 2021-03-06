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

