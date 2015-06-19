##1. Archivos primaros
Estos son los archivo necesarios para poder utilizar [Fast-Appi Clases](https://github.com/barjuegocreador93/Fast-Appi/tree/master/fast-appi_clases) 

1. `jquery-1.11.3.min.js`
2. `FST-APP.js`

### Codigo html después de la etiqueta body:

`<script src="jquery-1.11.3.min.js" type="text/javascript"></script>`

`<script src="FST-APP.js" type="text/javascript"></script>`

##2. Despues En su html...
Crea un script que permitirá utilizar las clases `acv` para buttons y `sc` para dinamizar los contenedores html.

     <script> $(document).ready(fucntion()
     {
         var My_app = new doc("acv","sc");
         My_app.main();
      });</script>

##3. en tu body:
### Crear un button y un contenedor html a dinamizar:

     <button class="acv1">Hola</button>
     <div class="sc1">Mundo</div>

### Mas buttons:

Un button que oculta y desoculta:
 
     <button class="acv2 activ_togg">Button Toggle</button>
     <div class="sc2">Wow 1</div>

Un contenedor con el titulo de su activador:

     <button class="acv3 getText">Esto</button>
     <div class="sc3 h_2">
          <section class="h_3"></section>
     </div>

Herencia de un button:

     <button class="acv3 addText"></button>
