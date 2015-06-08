## Tamanho Máximo

No máximo, **400** linhas para um único arquivo CSS (.less/.sass/.sty./.css)


## Referências

* [Arquiteturas CSS](https://speakerdeck.com/rafaelrinaldi/arquitetura-css)

* [BEM](https://en.bem.info/tutorials/quick-start-static/)

# Metodologia

***BEM*** segmenta o CSS em Blocos, Elementos e Modificadores. 

Os elementos pais são os blocos ( .form-contact ). 

Os elementos são os filhos desse bloco, como os campos do formulário e botões ( .form-contact__input, .form-contact__submit ). 

Os modificadores são os trechos CSS responsáveis por mudar o comportamento ou por conter uma regra muito específica ( .form-contact__message--error, . form-contact__message--success) 


## Nomenclatura

Os blocos são escritos normalmente e no caso de nomes compostos como:
* main-header
* form-contact
* sidebar-menu 

São separados por um único hífen/traço (-).

Os elementos devem ser nomeados com o **nome do elemento pai + "__" ( dois underscores ) + nome do elemento**.

Os modificadores devem conter o **nome completo do elemento  + "--" ( dois hífens ) + nome do estado/modificação**.

Ex.:

```css
.accordion {
  max-width: 600px;
  margin: 4rem auto;
  width: 90%;
  font-family: "Raleway", sans-serif;
  background: #f4f4f4;
}
.accordion__title {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 2px;
  padding: 1rem 1.5rem;
  background: #5B5F97;
  color: white;
  cursor: pointer;
  transition: .3s ease;
}
.accordion__title:hover {
  background: #484b77;
}
.accordion__copy {
  display: none;
  padding: 1rem 1.5rem 2rem 1.5rem;
  color: gray;
  line-height: 1.6;
  font-size: 14px;
  font-weight: 500;
}
.accordion__copy--open {
  display: block;
}
```

## Considerações

* Procure evitar repetir as mesmas estruturas, padronize em mixins, variáveis ou blocos genéricos
* Tente desaclopar o máximo do seu CSS ao conteúdo. Ex: Ao invés de utilizar
```css
.images-of-teacher  {(....)}
```

procure tornar algo mais reutilizável como:

```css
.gallery {(....)}
```
