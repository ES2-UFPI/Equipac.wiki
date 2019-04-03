# Arquitetura MVC <br>

## O laravel trabalha com a arquitetura MVC na construção de sistemas. <br>
* **Model** é a camada onde ficam nossas regras de negócio, nossas entidades e classes de acesso ao banco de dados.

* **View** é a responsável por apresentar as páginas e outros tipos de resultado para o usuário (ou mesmo para outros sistemas, que se comunicam). É a resposta que o framework envia para o navegador, que normalmente é um HTML.

* **Controller** é quem cuida de receber as requisições web e decidir o que fazer com elas. Nessa camada definimos quais modelos devem ser executados para determinada ação e para qual view vamos encaminhar a resposta. Em outras palavras, essa camada quem faz o link entre todas as outras.

## Aplicação do MVC nos diretórios criados pelo Laravel

* **app/User.php** É a camada do MVC Model, por padrão todas os modelos (Models) ficam armazenados dentro de app/. Para criar as models mais organizadas pode rodar o comando assim: “php artisan make:model Models\\Product” este comando vai criar o Model Product em app/Models/Product.php

* **app/Controllers/**: É onde fica as classes do MVC do Controller, ou seja, os controladores da aplicação ficam neste diretório.

* **resources/views/** Seguindo a regra do MVC aqui é onde fica por padrão os arquivos de views.

## Referências
> Turini, Rodrigo. PHP e Laravel: Crie aplicações web como um verdadeiro artesão. https://www.casadocodigo.com.br/products/livro-laravel-php: Editora, Casa do Código.

> Ferreira, Carlos. Estrutura do Framework PHP Laravel. 2017. https://blog.especializati.com.br/estrutura-do-framework-php-laravel/ Acesso em: 03 Abr. 2019.

