##Tamanho Máximo

No máximo, 400 linhas para um único arquivo PHP/PHTML.

## Padrões de codificação

Para WP : Seguir os padrões propostos pelo WordPress [aqui](http://codex.wordpress.org/pt-br:Padroes_de_Codificacao_do_WordPress).

## Nomenclatura

Funções e variáveis devem utilizar o CamelCase e ser altamente descritiva 

Ex:

__Errado:__

```php
function get_images( $color ) { ... }
```

__Certo:__

```php
function getAllImagesFromColorGallery( $color) { ... }

function getImagesFromGallery() { ... }
```

Classes devem ter as iniciais maiúsculas e devem ser separadas com underline(_) quando necessário.

Ex: 

__Errado:__

```php
class Controller_Common { ... }
```

__Certo:__

```php
class CTRShipping{ ... }

class ControllerShipping { ... }
```

## Métodos 

Os métodos devem ser curtos e objetivos, se mantendo em aproximadamente 20 linhas.
http://d.pr/i/1gbV9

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

