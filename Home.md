#Bienvenido al repositorio Fast-Appi wiki

Fast-Appi es un framework basado en JQuery que permite crear una Web dinámica y usando la mayoría de clases que te gustan nombrar en tu HTML5 sin más empecemos:

 * Con este js damos entarda al grafo:

`var api=new doc("apid","apcl");
api.addTitulos_bool=1;
$(document).ready(function()
{
api.main();
});`

`api` es una variable que contiene a un nuevo objeto `doc` que tiene 2 parámetros uno es una id y otro es una clase que se le pueden dar el nombre que sea. el grafo buscara los elementos HTML que tengan las `ids` u `clases` iguales a las que se introducen pero con un ligero cambio, los invito a clonar el repositorio y mirar el '`index.html`' donde hay explico todo.

* Clases nuevas genéricas:
   * Activadoras: Las clases activadoras se usan en donde usamos las id:

                      `nombre_id#`:Crear mas activadores del 1 al infinito.

                      `nombre_id#(_#)`:Crear un sub activador.
 
                      `activ_on `: Esta permite que la primera vez que se abra la pagina la id se active.

                      `activ_togg`:El activador no desaparece al presionarlo y hace su clase quede slideToggle.

   * Esclavas: las clases esclavas se usan al lado de la clases de los activadores:

                      `nombre_clase(#id)`:crear un esclavo de un activador.

                      `nombre_calse(#)_(#id)`:Crear un esclavo de un sub activador.

                      `scla_noTit`: No deja que se creen los titulos.

                      `nombre_clase#(_#)_off`: un activador podrá cerrar cualquier otro elemento.
                      
                      `Tit_(1...6)`:Crea un h(1...6) con el texto del activador si lo tiene.

Si coloca clases en div no saldran titulos, solo en etiquetas HTML5 por semántica.
		