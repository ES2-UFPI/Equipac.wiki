@messias-henrique

# API para mapas [Googlmapper]

Comece instalando esse pacote através do Composer.
Abra o arquivo “composer.json” do projeto Equipac para fazer o requerimento de “cornford/googlmapper”:

"require": {
      "cornford/googlmapper": "2.*"
}

Em seguida, atualize o Composer no Terminal:

composer update

Depois de atualizar o Composer, o próximo passo é adicionar o provedor de serviços. Abra “config/app.php” e adicione um novo item à matriz de provedores (providers):

Cornford\Googlmapper\MapperServiceProvider::class,

O próximo passo é apresentar a fachada. Abra “config/app.php” e adicione um novo item à matriz de aliases:

'Mapper' => Cornford\Googlmapper\Facades\MapperFacade::class,

Por fim, introduza os arquivos de configuração em seu aplicativo:

php artisan vendor:publish --provider="Cornford\Googlmapper\MapperServiceProvider" --tag=googlmapper

Você também precisa definir sua chave de API do Google Maps. Para obter a chave para o projeto, acesse esse link: https://console.developers.google.com/

# API para geração de PDF [DomPDF]

Comece instalando esse pacote através do Composer.
Abra o arquivo “composer.json” do projeto Equipac para fazer o requerimento de “barryvdh/laravel-dompdf”:

"require": {
"barryvdh/laravel-dompdf": "2.*"
}

Em seguida, atualize o Composer no Terminal:

composer update

Depois de atualizar o Composer, o próximo passo é adicionar o provedor de serviços. Abra “config/app.php” e adicione um novo item à matriz de provedores (providers):

Barryvdh\DomPDF\ServiceProvider::class,

O próximo passo é apresentar a fachada. Abra “config/app.php” e adicione um novo item à matriz de aliases:

'PDF' => Barryvdh\DomPDF\Facade::class,

Por fim, introduza os arquivos de configuração em seu aplicativo:

php artisan vendor:publish --provider="Barryvdh\DomPDF\ServiceProvider" --tag=dompdf

# API para envio de e-mails

O arquivo de configuração de e-mails no Laravel fica em “config/mail.php”

Nesse arquivo “mail.php” tem algumas configurações como: driver, host, port, from, encryption, username, password, sendmail, markdown.

* driver: Driver de envio de e-mails, por default é SMTP (Drivers suportados pelo Laravel: "smtp", "sendmail", "mailgun", "mandrill", "ses", "sparkpost", "log", "array").

* host: Endereço do host de autenticação do e-mail.

* port: Porta de envio do e-mail.

* from: Dados default (padrão) do nome e e-mail do remetente dos e-mails.

* encryption: Tipo de criptografia dos e-mails, normalmente tls ou ssl.

* username: Usuário de autenticação do e-mail.

* password: Senha de autenticação do e-mail.

* sendmail: Se estiver usando o driver de e-mail sendmail precisa especificar o path (caminho) Sendmail no servidor.

* markdown: Configurações para e-mails Markdown.

As classes para envio de e-mails no Laravel ficam armazenadas em app/Mail/

E para criar uma nova classe de envio de e-mails deve rodar esse comando do artisan:

php artisan make:mail SendMailUser

SendMailUser é o novo arquivo de classe para definição e envio do e-mail.