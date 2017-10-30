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

