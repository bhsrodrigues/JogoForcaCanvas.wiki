Bem vindo a Wiki do Jogo de Forca. 

### Configurar arquivo do jogo

Para configurar os termos, é necessário editar o arquivo _**gameInfo.js**_. Por padrão, o arquivo virá como abaixo.

```javascript
var categoryList = ["Bandas", "Filmes", "Livros"];

var bands = ["Metallica", "Iron Maiden", "Arctic Monkeys"];
var movies = ["Se beber não case", "Pulp Fiction", "Clube da Luta", "Borat: o segundo melhor repórter do glorioso país Cazaquistão viaja à América"];
var books = ["O iluminado", "A batalha do apocalipse", "Dança da morte"];
var optionsInGame = [bands,movies,books];
```

### Adicionando categoria

Para adicionar uma nova categoria, basta colocar o item dentro entre parênteses nos colchetes ao lado de categoryList. Cada novo item deve estar entre aspas e separado por vírgula.
Exemplo: 

Antes

```javascript
var categoryList = ["Bandas", "Filmes", "Livros"];
```

Depois

```javascript
var categoryList = ["Bandas", "Filmes", "Livros", "Músicas"];
```

### Adicionando itens na categoria nova
Basta criar uma nova lista (array) abaixo dos itens existentes (bands, books, movies), seguindo o padrão dos anteriores (sem acentuação, pontuação ou cedilha) e remetendo à categoria adicionada:
```javascript

/*...*/
var books = ["O iluminado", "A batalha do apocalipse", "Dança da morte"];
var songs = [];
```

Para adicionar os itens, basta fazer o mesmo que foi feito ao adicionar uma nova categoria:

```javascript

/*...*/
var books = ["O iluminado", "A batalha do apocalipse", "Dança da morte"];
var songs = ["Aluga-se", "The Beautifull People"];
```

Por último passo, basta adicionar o array criado na lista optionInGame (nesse caso, sem aspas). Para adicionar nesse item, deverá estar na mesma ordem do categoryList:

Exemplo
```javascript
/*...*/

var songs = ["Aluga-se", "The Beautifull People"];
var optionsInGame = [bands,movies,books, songs];
```

Ao final o arquivo ficaria dessa forma:

```javascript
var categoryList = ["Bandas", "Filmes", "Livros", "Músicas"];

var bands = ["Metallica", "Iron Maiden", "Arctic Monkeys"];
var movies = ["Se beber não case", "Pulp Fiction", "Clube da Luta", "Borat: o segundo melhor repórter do glorioso país Cazaquistão viaja à América"];
var books = ["O iluminado", "A batalha do apocalipse", "Dança da morte"];
var songs = ["Aluga-se", "The Beautifull People"];
var optionsInGame = [bands,movies,books, songs];
```