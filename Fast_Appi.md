# Prueva el codigo:

[Fast-Api Code](https://www.codecademy.com/es/teraRunner66919/codebits/uTaY68)

***
##1. Archivos primarios
>_Estos son los archivo necesarios para poder utilizar_ [Fast-Appi](https://github.com/barjuegocreador93/Fast-Appi/tree/master/js) 

1. `jquery-1.11.3.min.js`
2. `FST-APP.js`

### Código html después de la etiqueta body:

`<script src="jquery-1.11.3.min.js" type="text/javascript"></script>`

`<script src="FST-APP.js" type="text/javascript"></script>`

##2. Después En su html...
>_Crea un script que permitirá utilizar las clases `acv` para buttons y `sc` para dinamizar los contenedores html._

     <script> $(document).ready(function()
     {
         var My_app = new doc("acv","sc");
         My_app.main();
      });</script>

##3. en tu body:
### Crear un button y un contenedor html a dinamizar:

     <button class="acv1">Hola</button>
     <div class="sc1">Mundo</div>

### Mas buttons:
>_Un button que oculta y desoculta:_
 
     <button class="acv2 activ_togg">Button Toggle</button>
     <div class="sc2">Wow 1</div>

>_Un contenedor con el titulo de su activador:_

     <button class="acv3 getText">Esto</button>
     <div class="sc3 h_2">
          <section class="h_3"></section>
     </div>

>_Herencia de un button:_

     <button class="acv3 addText"></button>

>_Sub buttons de un button_

     <button class="acv4">Este tiene sub botones</button>
     <div class="sc4">
          <button class="acv4_1 getText">Sub 1</button>
          <button class="acv4_2 getText">Sub 2</button>
          <button class="acv4_3 getText">Sub 3 tiene mas botones!!</button>
     </div>
     <div class="sc4_1 h_4"></div>
     <div class="sc4_2 h_4"></div>
     <div class="sc4_3 h_4">
         <button class="acv4_3_1 getText">4 Sub 3 1</button> 
     </div>
     <div class="sc4_3_1 h_5"></div>

## Crear un índice de la app:

     <div class="acv_Index"></div>


> _Este captura todos los botones de todas las clases que empiecen por `acv` y al mimso tiempo la clase `getText` y los ubica dentro del div como un índice de un libro._

## Si se tienen dos o más objetos del tipo `doc` como:

     <body>
          <button class="a1id1 getText">Btn 1 app_1</button>
          <div class="a1cl1 h_1 a2cl1_off"></div> <!-- 1 -->
          <button class="a2id1 getText">Btn 2 app_2</button>
          <div class="a2cl1 h_2"></div>
     </body>

     <script> var app_1= new doc("a1id","a1cl");
     var app_2= new doc("a2id","a2cl");
     app_1.main();
     app_2.main(); </script>

> _`<!-- 1 -->` Para que una clase de un objeto pueda ocultar el contenedor bajo el poder de otra clase de otro objeto se utiliza la clase `nombreClase_off`_
   
## Calses especiales:

>_Puedes uasr a la clase esclava de tu activador para abrir elementos solamente o cerrarlos!! con sc#_off sc#_on_

`<header class="sc1_off sc2_on"><h1>Title Web</h1></header>`
  

