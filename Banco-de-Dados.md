# Banco de Dados para a aplicação - Mysql e Laravel

## Conectar o Laravel ao Banco de Dados MySQL

O arquivo de configuração de database do Laravel fica em config/database.php 
Neste arquivo fica centralizado as configurações de acesso ao banco de dados.

A primeira configuração é o “default” que define o tipo de conexão que vai utilizar, é nessa opção que informamos a conexão que vamos trabalhar.

Por padrão está assim:

* 'default' => env('DB_CONNECTION', 'mysql'),
Essa configuração vai pegar o valor “DB_CONNECTION” no arquivo .env, e caso não exista retorna o valor “mysql” para “default“.

### No arquivo .env defina a configuração de conexão ao banco de dados como mysql, veja:

* DB_CONNECTION=mysql
Ao definir no que o “default” no arquivo config/database.php é “mysql” isso faz que as configurações de acesso ao banco de dados pegue o valor “mysql” do array “connections“.

Em “connections” tem todas as configurações de acesso ao banco de dados, veja que por padrão o Laravel já tem algumas pré-configurações para diferentes bancos de dados, como: SQLite (sqlite), MySQL (mysql), Postgres (pgsql) e SQL Server (sqlsrv).

###  'mysql' => [
    'driver' => 'mysql',
    'host' => env('DB_HOST', '127.0.0.1'),
    'port' => env('DB_PORT', '3306'),
    'database' => env('DB_DATABASE', 'forge'),
    'username' => env('DB_USERNAME', 'forge'),
    'password' => env('DB_PASSWORD', ''),
    'charset' => 'utf8mb4',
    'collation' => 'utf8mb4_unicode_ci',
    'prefix' => '',
    'strict' => true,
    'engine' => null,
],

driver * Driver de conexão ao banco de dados (PDO)

host *  Host de conexão (IP ou nome do servidor)

port * Porta de acesso ao banco de dados, por padrão 3306

database * Database de conexão

username * Usuário de acesso ao database

password * Senha de acesso ao database

charset * Formato de codificação de caracteres

collation * Codificação de caracteres no database

prefix * Prefixos das tabelas, como por exemplo wp_

 