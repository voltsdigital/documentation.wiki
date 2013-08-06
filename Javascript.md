## Padrões de codificação

Nunca utilizar Javascript inline.

O Javascript (quando utilizado em websites) nunca deve obstruir a navegação do usuário ([Unobtrusive Javascript](http://en.wikipedia.org/wiki/Unobtrusive_JavaScript)).

Utilizar formato padrão de JS orientado a objetos [[link(?)]]().

## Nomenclatura

Nomes de funções e variáveis sempre em minúsculas e separadas com underline (_) sempre que necessário.

Ex.:

__Correto:__

```javascript
function init_events() { ... }
```

__Errado:__

```javascript
function initEvents() { ... }
```