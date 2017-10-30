# Ciclo de vida

Los componentes de Vue pasan por diferentes estados cuando se crean: se tiene compilar la plantilla, añadir el elemento al DOM, observar los datos. Un componente es una pieza de la aplicación en la que podemos encapsular código potencialmente reutilizable.Típicamente será un trozo de JS + una plantilla + un estilo.
Entonces gráficamente Vue nos proporciona el siguiente diagrama para distinguir estos estados

![](https://vuejs.org/images/lifecycle.png)
Cada uno de estos estados en rojo, created, beforeCompile, compiled, hacen referencia a un estado donde podemos establecer funciones en nuestro viewmodel para que se ejecuten cuando se han alcanzado estos estados. 

```
new Vue({
  el: '#app',
  data: {
    films: []
  },
  created: function () {
    console.log('component created!');
  },
  methods: {
    toggleSeen: function (film) {
      film.seen = !film.seen
    }
  }
})
```
Es decir después de haber creado mi componente app, le asigno una función que hará algo luego de que dicho componente sea creado. Este componente puede pasar mensajes desde mi vista a mi data declarada sin problemas. 

# Nuestro caso

Para nuestro caso especifico, Vue presenta la visualización básica de un buscador, sin embargo la interacción desde el buscador con palabas simples hacia el backend y la base de datos es lo que nos  interesa.

Particularmente en el componente App del archivo main.js se declara una variable data,con origin, un string que recibira la consulta y la guardara en un query en el body, el cual sera enviado como un post a la dirección _http://localhost/rest/books/word_ que corresponde a la base de datos de los libros, obtenida mediante el backend.
```
new Vue({
  el: '#app',

  data: {
       message: ' ',
       origin:''
        },
methods:{
	post: function(){
    this.$http.post('http://localhost/rest/books/word', {query: this.message}).then (response => {
  	   console.log(response.data);
       this.origin = response.data
    });
  }}
})
```
![](https://puu.sh/yajNG/d45e567f89.png)