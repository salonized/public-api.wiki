Wij sturen via de [JavaScript messages API](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage#The_dispatched_event) een event naar het parent window. Door de code in het volgende voorbeeld kun je luisteren naar dit soort messages. Wanneer een boeking is afgerond kun je de gebruiker bijvoorbeeld doorsturen naar een bedank pagina of logica uitvoeren om de actie te tracken.

```js
window.addEventListener("message", function(e) {
  if (e.data === 'complete.sz.booking') {
    // perform action
  }
});
```