A partir deste momento, vamos começar a criar a estrutura real de nossa aplicação. Até agora, temos trabalhado com modelos tais como `Email` ou até mesmo um `HelloController` apenas para fins didáticos, mas o que importa mesmo é que passemos a utilizar os modelos _da regra de negócio_ para nossa aplicação, que é um _gerenciador de tarefas_, ou "ToDo application". 

### Pensando na modelagem dos dados
Uma aplicação de ToDo tasks é basicamente composta por 2 modelos principais:

- Task
- Owner da task (User)

Claro que mais modelos poderão surgir, mas ao invés de pensarmos na aplicação como um todo, uma abordagem mais eficiente seria fazermos a aplicação em _pequenas etapas_. Sendo assim, um "desenho" inicial da nossa app poderia ser:

- Home page (pública)
- Home page (privada, a página onde o user vê as tasks)
- Pagina de Login
- Pagina de registro

### Home page (pública)
A homepage pública é a pagina que todas as pessoas conseguem ver. É a raiz da nossa aplicação. Em alguns projetos, é também conhecida como "página institucional do produto".

Na primeira versão da nossa homepage, vamos apresentar um _HTML com link para a página de Login_ (que ainda não existe também, mas vamos implementar nas sessões seguintes). 

Começamos, então, escrevendo um teste HTTP para esta página:
```
request = "GET / HTTP/1.1\r\n\r\n\r\n"
server.puts(request)

expected = %{
  HTTP/1.1 200\r\n
  Content-Type: text/html
  \r\n\r\n
  <a href="/login">Login</a>
}

assert_equal expected, response
```
Para fazer este teste passar, basta criarmos a estrutura MVC que já temos bem definida no projeto. Vamos replicar exatamente o que fizemos com os `Emails`: criar a _rota, o controller, o model (se necessário) e a view_. Neste teste, não será preciso criarmos um Model.
```
# routes
'GET /' => :get_homepage_route

# controller
class HomeController < BaseController
  def show
    body = HomeViewModel.show

    render status: 200, body: body, 'Content-Type' => 'text/html'
  end
end

# view model
class HomeViewModel
  def self.show
    "<a href=\"/login\">Login</a>"
  end
end
```

## Conclusão
Nesta sessão implementamos a homepage (`/`) com um link para o login. Fizemos com a prática de TDD e aproveitando a estrutura MVC que já havíamos criado previamente. Por enquanto o link para o login não funciona, pelo que será implementado nas próximas sessões. 


