# Instalação do PHP
* Baixar e instalar o PHP na versão 7.3.4 através do link: <a href="https://windows.php.net/downloads/releases/php-7.3.4-Win32-VC15-x64.zip">PHP_7.3.4.zip</a>
* Apos o download, extrair para pasta Em C:\PHP.
* procurar o arquivo php.ini-development em C:\PHP e copiar e colar com o nome php.ini.
* Procurar por ";extension=fileinfo" e remover o ";".

# Composer
O instalador irá baixar o compositor para você e configurar sua variável de ambiente PATH para que você possa simplesmente chamar `composer` de qualquer diretório.
Faça o download e execute o <a href="https://getcomposer.org/Composer-Setup.exe">Composer-Setup.exe</a> - ele instalará a versão mais recente do compositor sempre que for executada.

# Laravel
Instalador Via Laravel
Primeiro, baixe o instalador do Laravel usando o Composer:<br><br>
`composer global require laravel/installer` <br><br>
Certifique-se de colocar o diretório `bin` do fornecedor em todo o sistema do compositor  `$PATH` para que o executável do laravel possa ser localizado pelo seu sistema. Este diretório existe em locais diferentes com base no seu sistema operacional; no entanto, alguns locais comuns incluem:

`macOS: $HOME/.composer/vendor/bin` <br>
`GNU / Linux Distributions: $HOME/.config/composer/vendor/bin` <br>
`Windows: %USERPROFILE%\AppData\Roaming\Composer\vendor\bin` <br>

Uma vez instalado, o comando criará uma nova instalação do Laravel no diretório que você especificar. Por exemplo, criará um diretório chamado **Equipac** contendo uma nova instalação do Laravel com todas as dependências do Laravel já instaladas:

`laravel new Equipac`


