##Tamanho Máximo

No máximo, 400 linhas para um único arquivo PHP/PHTML.

## Padrões de codificação

Para WP : Seguir os padrões propostos pelo WordPress [aqui](http://codex.wordpress.org/pt-br:Padroes_de_Codificacao_do_WordPress).

## Nomenclatura

Funções e variáveis devem ser sempre minúsculas e separadas com underline (_) quando necessário.

Ex:

__Correto:__

```php
function my_function() { ... }
```

__Errado:__

```php
function myFunction() { ... }

function myfunction() { ... }
```

Classes devem ter as iniciais maiúsculas e devem ser separadas com underline(_) quando necessário.

Ex: 

__Correto:__

```php
class WP_Query { ... }
```

__Errado:__

```php
class wp_query { ... }

class wpQuery { ... }
```

## Indentação

Quando utilizado PHP junto com HTML, manter a ordem da indentação, como se fosse uma coisa só e utilizar as sintaxe com dois-pontos para as estrutura de controle: if, for, foreach, while, switch, etc.

Ex.:

__Correto:__

```php
<?php foreach( $a as $b ) : ?>
    <p><?php echo $b ?></p>
<?php endforeach ?>
```

__Errado:__

```php
<?php foreach( $a as $b ) { ?>
<p><?php echo $b ?></p>
<?php } ?>
```


## Internacionalização (i18n)

Ao iniciar um site multi idiomas no WordPress, utilizar a versão em inglês do WP e fazer todas as strings em inglês. Depois traduzir para as línguas necessárias utilizando o plugin Codestyling Localization.

