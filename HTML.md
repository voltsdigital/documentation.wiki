## Tamanho Máximo

No máximo, 100 linhas para um único arquivo HTML.


## Marcação

A marcação deve respeitar os padrões do xHTML. A semântica do HTML 5 deve ser aplicada também

## Nomenclatura

Todos os nomes de classes e IDs devem ser separados por um "-" (traço).

Ex.:

__Correto:__

```html
<div class="main-container"></div>
```

__Errado:__

```html
<div class="main_container"></div>

<div class="mainContainer"></div>
```

## Indentação

Tanto a linguagem de marcação (HTML) como a linguagem de servidor (PHP, por exemplo), quando escritas juntas, devem seguir a ordem correta para indentação.

Ex.:

```php
<?php if( $cont > 2 ) : ?>
    <div class="counter-<?php echo $cont ?>
<?php endif ?>
```

## Validação

Utlizar sempre marcação semântica e válida conforme o [W3C Validator](http://validator.w3.org/)