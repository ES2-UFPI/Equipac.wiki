# PHPUnit

## Configuração

* Com o Laravel já configurado, cria-se um novo projeto Laravel, com o nome "introducao-phpunit": 

```php
   laravel new introducao-phpunit
```

## Criando um novo teste

* O primeiro passo é criar uma nova classe de teste. As classes de teste ficam armazenadas em ./teste/ no diretório da aplicação. Cada classe de teste é nomeada com o final "Test.php".
  Podemos criar uma nova classe manuelmente, ou executar o comando:

```php
   php artisan make:test MeuPrimeiroTest
```

## Executando testes

* Você pode executar seus testes executando o comando phpunit:
  
```php
    ./vendor/bin/phpunit
```

## Escrevendo um teste básico

* Crie um novo arquivo no diretório ```./app/``` chamado Caixa.php e copie essa classe de exemplo:

```php
<?php
namespace App;
class Caixa
{
    protected $items = [];

    public function __construct($items = [])
    {
        $this->items = $items;
    }

    public function contem($item)
    {
        return in_array($item, $this->items);
    }
   
    public function pegarUm()
    {
        return array_shift($this->items);
    }
  
    public function comecaCom($letra)
    {
        return array_filter($this->items, function ($item) use ($letra) {
            return stripos($item, $letra) === 0;
        });
    }
}
```

* Em seguida, abra a classe ```./tests/MeuPrimeiroTest.php``` (que foi criada anteriormente) e remova o método testExample que foi criado por padrão. A classe deve ficar vazia.

* Vamos agora usar sete das asserções básicas do PHPUnit para escrever testes para nossa classe Box. Essas afirmações são:

1. assertTrue()
2. assertFalse()
3. assertEquals()
4. assertNull()
5. assertContains()
6. assertCount()
7. assertEmpty()

## assertTrue() e assertFalse() 
* assertTrue() e assertFalse() permitem afirmar que um valor é igual a verdadeiro ou falso. São utilizados para testar métodos que retornam valores booleanos.

* Na classe Caixa, temos um método chamado ```contem($item)```, que retorna true ou false quando o item especificado está na caixa ou não.

Para escrever um teste para isso no PHPUnit, podemos fazer o seguinte:


```php
<?php
use App\Caixa;
class MeuPrimeiroTest extends TestCase
{
    public function testCaixaContemItem()
    {
        $caixa = new Caixa(['carro', 'mochila', 'garfo']);
        $this->assertTrue($caixa->contem('mochila'));
        $this->assertFalse($caixa->contem('cubo magico'));
    }
}
```


* Se você executar o comando ./vendor/bin/phpunit agora, você perceberá que a saída conclui:

```php
OK (2 tests, 4 assertions)
```

  Isso significa que os testes foram aprovados.

## assertEquals() and assertNull()

* assertEquals() é usado para comparar o valor real da variável com o valor esperado. Queremos usá-lo para verificar se o valor da função pegarUm() é um item que existe atualmente na caixa. Como o método pegarUm() retorna um valor nulo quando a caixa está vazia, podemos usar assertNull() para verificar isso também.

* Ao contrário de assertTrue(), assertFalse() e assertNull(), assertEquals() aceita dois parâmetros. O primeiro é o valor esperado e o segundo é o valor real.

```php
<?php
use App\Caixa;

class MeuPrimeiroTest extends TestCase
{
    public function testCaixaContemItem()
    {
        $caixa = new Caixa(['carro', 'mochila', 'garfo']);
        $this->assertTrue($caixa->contem('mochila'));
        $this->assertFalse($caixa->contem('cubo magico'));
    }

    public function testCaixaContemUmItem()
    {
        $caixa = new Caixa(['lençol']);
        $this->assertEquals('lençol', $caixa->pegarUm());
        // Null, agora a caixa está vazia
        $this->assertNull($caixa->pegarUm());
    }
}
```

Execute o comando ```./vendor/bin/phpunit``` e você deverá ver:

```php
OK (3 tests, 6 assertions)
```

## assertContains(), assertCount(), and assertEmpty()

* Funcionam com string. 
*  assertContains() afirma que um valor esperado existe dentro da matriz fornecida.
* assertCount() afirma que o número de itens na matriz corresponde à quantidade especificada
* assertEmpty() afirma que a matriz fornecida está vazia.

* Implementamos um teste para esses asserts:

```php
<?php
use App\Caixa;

class MeuPrimeiroTest extends TestCase
{
    public function testCaixaContemItem()
    {
        $caixa = new Caixa(['carro', 'mochila', 'garfo']);

        $this->assertTrue($caixa->contem('mochila'));
        $this->assertFalse($caixa->contem('cubo magico'));
    }

    public function testCaixaContemUmItem()
    {
        $caixa = new Caixa(['lençol']);

        $this->assertEquals('lençol', $caixa->pegarUm());

        // Null, agora a caixa está vazia
        $this->assertNull($caixa->pegarUm());
    }

    public function testComecaComLetra()
    {
        $caixa = new Caixa(['cooler', 'mouse', 'fone', 'celular', 'computador']);

        $results = $caixa->comecaCom('c');

        $this->assertCount(3, $results);
        $this->assertContains('cooler', $results);
        $this->assertContains('celular', $results);
        $this->assertContains('computador', $results);

        // Vai devolver um array vazio
        $this->assertEmpty($caixa->comecaCom('s'));
    }
}
```
Executando com o comando ```./vendor/bin/phpunit``` temos:

```php
OK (4 tests, 9 assertions)
```