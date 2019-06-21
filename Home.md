# Style sheet

### Colors

cuando se agregan colores con transparencia, se tienen que poner con formato rgba, y el nombre tendria que ser [color]Shadow[numero de porcentaje de opacidad]
ej: `blackShadow66: rgba(0, 0, 0, 0.66)`

https://jsfiddle.net/teddyrised/g02s07n4/embedded/result/ -> transformar hex de 8 digitos (con transparencia) a rgba `#00000066 -> rgba(0,0,0,0.4)`

# Good practices

- no usar map de elementos dentro de un scrollview -> usar flatlist
- dentro de cada reducer dejar el ultimo elemento como `case ERASE_ALL_DATA_IN_STORE: return initialState;` esto se llama cuando el user se desloguea y se limpia el state de la app
- StyledComponents must be start with "_", example <_Container/> 