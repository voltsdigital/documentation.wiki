## Padrões de codificação

Nunca utilizar Javascript inline.

O Javascript (quando utilizado em websites) nunca deve obstruir a navegação do usuário ([Unobtrusive Javascript](http://en.wikipedia.org/wiki/Unobtrusive_JavaScript)).

Utilizar formato padrão de JS orientado a objetos [[link(?)]]().

Utilizar os controllers dentro de um escopo : **[IIFE](http://tutsmais.com.br/blog/javascript-2/o-que-e-iife-no-javascript/)**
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

## Desempenho

Evitar excessivos binds a elementos do topo do DOM, se possível, deixá-los o mais próximo possível do elemento alvo

_[Fonte 1](http://stackoverflow.com/questions/12251266/does-performance-suffer-if-i-attach-onclick-events-to-body)_

_[Fonte 2](http://www.sitepoint.com/jquery-body-on-document-on/)_