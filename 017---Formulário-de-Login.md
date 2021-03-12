[Na sessão anterior](https://github.com/leandronsp/yata/wiki/016---Home-page-com-Login), implementamos a homepage com o link para o login, link esse que será implementado nesta sessão.

### Comportamento do link
O quê queremos que aconteça quando o user clicar no link? Um comportamento muito comum é que abra outra página contendo um formulário _com os campos_ para preenchimento, usualmente sendo _email_ e _password_.

Vamos escrever um teste HTTP para esta página:
```
request = "GET /login HTTP/1.1\r\n\r\n\r\n"
server.puts(request)

expected = %{
  HTTP/1.1 200\r\n
  Content-Type: text/html
  \r\n\r\n
  ----> HTML com o formulário <-----
}

assert_equal expected, response
```
Omitimos o HTML com o formulário para não ficar muito extenso, entretanto, criarmos teste para conferir conteúdo HTML, apesar de ser um teste completo, não é escalável em termos de manutenção pois faz com que os testes fiquem falhando para qualquer alteração pequena que seja feita no HTML do formulário. Podemos fazer a assertion com base em match com _expressão regular_:
```
assert response.match(/^HTTP\/1\.1\s200\r\n.*?/)
```
Assim, pelo menos nosso teste espera que a resposta seja `200`, sem se importar com o corpo da resposta, o que para o momento parece ser o suficiente.

