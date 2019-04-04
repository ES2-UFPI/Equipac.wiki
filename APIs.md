## API para mapas [Googlmapper]

### Comece instalando esse pacote através do Composer.
### Abra o arquivo “composer.json” do projeto Equipac para fazer o requerimento de “cornford/googlmapper”:

### "require": {
###     "cornford/googlmapper": "2.*"
### }

### Em seguida, atualize o Composer no Terminal:

###      composer update

### Depois de atualizar o Composer, o próximo passo é adicionar o provedor de serviços. Abra “config/app.php” e adicione um novo item à matriz de provedores (providers):

###      Cornford\Googlmapper\MapperServiceProvider::class,

### O próximo passo é apresentar a fachada. Abra “config/app.php” e adicione um novo item à matriz de aliases:

###     'Mapper' => Cornford\Googlmapper\Facades\MapperFacade::class,

### Por fim, introduza os arquivos de configuração em seu aplicativo:

###     php artisan vendor:publish --provider="Cornford\Googlmapper\MapperServiceProvider" --tag=googlmapper

### Você também precisa definir sua chave de API do Google Maps. Para obter a chave para o projeto, acesse esse link: https://console.developers.google.com/