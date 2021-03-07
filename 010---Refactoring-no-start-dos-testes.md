Até agora, a cada vez que precisamos correr os testes, temos sempre que lembrar de subir o servidor. Indo além, a cada mudança no código do servidor, este tem de ser reiniciado, fazendo assim com que o tempo de desenvolvimento seja afetado. 

Ao trabalhar com TDD, uma característica muito importante é que nossos testes sejam rápidos, além de que não deveríamos nos preocupar com detalhes de infra-estrutura. 

Idealmente, ao rodar o comando `rake test`, este deveria:

- Subir um TCP server
- Executar os testes
- Terminar o TCP server

Para resolver isto, um pequeno _shell script_ já é suficiente:

`bin/test`
```
ruby ./bin/server &     <----- Inicia o servidor em background
                                       
echo $! > ./tmp/pids/server.pid     <---------- Coloca o PID do último comando num arquivo temporário  
                                      
ruby test/suite.rb                  <---------- Executa todos os testes  
                                      
serverpid=$(cat ./tmp/pids/server.pid)  <---------- Busca o PID do server que foi guardado no arquivo temp
rm ./tmp/pids/*                       
kill -9 $serverpid     <---------- Termina o PID (processo) do servidor                
```
Desta forma, não precisamos mais subir o servidor para correr os testes. Basta:
```
rake test
```
...que tudo funciona conforme esperado. 