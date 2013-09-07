## Uso básico do Schema.org

Basicamente usa-se 3 atributos: __itemscope, itemtype e itemprop__. 

* o __itemscope__ serve para setar o escopo de um conteúdo a ser marcado com o schema.org;
* o __itemtype__ para dizer o tipo de schema a ser utilizado;
* o __itemprop__ marca a propriedade do elemento.

Para exemplificar, uma postagem de blog:

```html
<article itemscope itemtype="http://schema.org/Blog">
  <header>
    <a href="#" class="category">Notícias</a>
    <h1 itemprop="title">Lorem ipsum dolor sit amet, consectetur adipisicing elit. At, cum?</h1>
    <time itemprop="datePublished" datetime="2013-03-03">03/03/2013</time>
  </header>

  <figure>
    <img itemprop="image" src="http://lorempixel.com/400/265" alt="" width="400" height="265" />
  </figure>

    <div class="post-entry" itemprop="articleBody">
      <p class="excerpt" itemprop="description">Lorem ipsum dolor sit amet, consectetur adipisicing elit. Tempora, dolor, natus, sunt ab ex modi quisquam voluptates aliquam nostrum cumque adipisci iste! Praesentium, dolore, nihil commodi iusto autem non sequi?</p>
    </div>
    
    <a href="#" class="read-more" itemprop="link">Leia mais</a>
</article>
```

O __article__ foi marcado com __itemscope__ e __itemtype="http://schema.org/Blog"__, pois ele é o escopo do schema.org, e o tipo dele é uma postagem de Blog.

dentro do escopo, marcamos as propriedades:

__h1__ é o título __(itemprop="title")__, __time__ é a data de publicação __(itemprop="datePublished")__. Usando o atributo datetime no formato ISO, os robôs conseguem fazer a leitura da data corretamente.

A __img__ é a imagem referente ao post __(itemprop="image")__.

A div com classe __post-entry__ é o texto do artigo __(itemprop="articleBody")__ e o primeiro parágrafo é o resumo/descrição do post __(itemprop="description")__.

E o link "Leia mais" no final com o link para o post __(itemprop="link")__.

Todas os valores possíveis para __itemprop__ e __itemtype__ estão no site do schema.org.

---

Com essas poucas informações a mais no HTML, ajudamos os robôs do Google, Yahoo! e Microsoft que utilizam o schema.org a indexar mais facilmente nossos sites, oferecendo resultados mais ricos para o usuário que faz a busca.

Para ver a documentação completa do schema.org [clique aqui](http://schema.org).