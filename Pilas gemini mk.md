### Crear una variable con nombre velocidad y valor 5

```javascript
velocidad = 5;
```
### Generar un número aleatorio entre 0 y 10.

```javascript
let numero_aleatorio = this.pilas.azar(0,10)
```
### Hacer la posición al azar de un actor.

```javascript
this.x = this.pilas.azar(-200, 200);
  this.y = this.pilas.azar(-230, 230);
```

### Hacer la posición al azar de un actor cuando comienza.

```javascript
iniciar() {
  this.x = this.pilas.azar(-400, 600);
  this.y = this.pilas.azar(30, 600);
}
```
### Hacer la posición en X al azar de un actor.

```javascript
this.x = this.pilas.azar(-300, 300);
```
### Hacer la posición en Y al azar de un actor.

```javascript
this.y = this.pilas.azar(-250, 250);
```
### Hacer la posición X al azar cuando se hace click.

```javascript
cuando_hace_click() {
  this.x = this.pilas.azar(-400, 400);
}
```
### Hacer la posición Y al azar cuando se hace click.

```javascript
cuando_hace_click() {
  this.y = this.pilas.azar(-300, 300);
}
```
### Mover al actor a una posición al azar cada segundo.

```javascript
cada_segundo() {
    this.x = this.pilas.azar(-200, 200);
    this.y = this.pilas.azar(-200, 200);
  }
}
```
### Cambiar la posición X al azar cuando se presiona una tecla.

```javascript
cuando_pulsa_tecla() {
  this.x = this.pilas.azar(-350, 350);
}
```
### Cambiar la posición Y al azar cuando se presiona una tecla.

```javascript
cuando_pulsa_tecla() {
  this.y = this.pilas.azar(-250, 250);
}
```
### Hacer que el actor se mueva a una posición al azar cuando colisiona.

```javascript
cuando_colisiona() {
  this.x = this.pilas.azar(-400, 400);
  this.y = this.pilas.azar(-300, 300);
}
```
### Hacer que el actor cambie su posición al azar al terminar una animación.

```javascript
cuando_termina_animacion() {
  this.x = this.pilas.azar(-200, 200);
  this.y = this.pilas.azar(-200, 200);
}
```
### Clonar cuando hace click sobre el actor.

```javascript
  cuando_hace_click(x: number, y: number, evento) {
  let clonacion = this.pilas.clonar(this.nombre);
  clonacion.x = this.x + 5;
  clonacion.y = this.y;
  }
```
### Clonar al iniciar.

```javascript
iniciar() {
  let clonacion = this.pilas.clonar(this.nombre);
  clonacion.x = this.x - 25;
  clonacion.y = this.y + 10;
  }
```
### Clonar cuando se presiona una tecla.

```javascript
cuando_pulsa_tecla(tecla: string) {
  let clonacion = this.pilas.clonar(this.nombre);
  clonacion.x = this.x + 15;
  clonacion.y = this.y - 10;
}
```
### Clonar cuando el actor colisiona con otro.

```javascript
cuando_colisiona(otro_actor: Actor) {
  let clonacion = this.pilas.clonar(this.nombre);
  clonacion.x = this.x - 20;
  clonacion.y = this.y + 20;
}
```
### Clonar al terminar una animación.

```javascript
cuando_finaliza_animacion(){
  let clonacion = this.pilas.clonar(this.nombre);
  clonacion.x = this.x + 30;
  clonacion.y = this.y;
}
```
### Clonar al iniciar y moverlo a una posición aleatoria.

```javascript
iniciar() {
  let clonacion = this.pilas.clonar("nombre del actor a clonar");
  clonacion.x = this.pilas.azar(-400, 400);
  clonacion.y = this.pilas.azar(-300, 300);
}
```
### Clonar un actor cada 5 segundos.

```javascript
cada_segundo(segundos: number) {
  if (segundos % 5 === 0) {
    let clonacion = this.pilas.clonar(this.nombre);
    clonacion.x = this.x - 10;
    clonacion.y = this.y + 10;
  }
}
```
### Clonar cuando el actor recibe un mensaje.

```javascript
cuando_llega_un_mensaje(mensaje: string) {
  let clonacion = this.pilas.clonar(this.nombre);
  clonacion.x = this.x + 25;
  clonacion.y = this.y + 25;
}
```
### Clonar al iniciar y darle una posición relativa.

```javascript
iniciar() {
  let clonacion = this.pilas.clonar(this.nombre);
  clonacion.x = this.x + 100;
  clonacion.y = this.y - 50;
}
```
### Mover el actor a la derecha.

```javascript
actualizar() {
  this.x += 5;
  }
```
### Mover el actor a la izquierda.

```javascript
actualizar() {
  this.x -= 8;
  }
```
### Mover el actor hacia arriba.

```javascript
actualizar() {
  this.y += 15;
  }
```
### Mover el actor hacia abajo.

```javascript
actualizar() {
  this.y -= 10;
  }
```
### Mover el actor en diagonal.

```javascript
actualizar() {
  this.x -= 10;
  this.y -= 10;
  }
```
### Mover actor hacia arriba cuando se pulsa la tecla w.

```javascript
actualizar() {
  if (this.control.tecla_d) {
  this.y += 5;
  }
  }
```
### Mover actor a la izquierda cuando se pulsa la tecla a.

```javascript
actualizar() {
  if (this.control.tecla_a) {
  this.x -= 10;
  }
  }
```
### Mover actor hacia abajo cuando se pulsa la tecla s.

```javascript
actualizar() {
  if (this.control.tecla_s) {
  this.y -= 5;
  }
  }
```
### Mover actor hacia la derecha cuando se pulsa la tecla d.

```javascript
actualizar() {
  if (this.control.tecla_d) {
  this.x += 5;
  }
  }
```
### Mover el actor a la izquierda y eliminar si se sale de la pantalla

```javascript
actualizar() {
 let velocidad = 5;
 this.x -= velocidad;
 if (this.x < -250) {
 this.eliminar();
 }
 }
```
### Saltar o impulsar cuando hace click sobre el actor

```javascript
cuando_hace_click(x: number, y: number, evento) {
  this.impulsar(0, 10);
  this.pilas.reproducir_sonido("salto-corto");
}
```
### Saltar o impulsar cuando hacen click en la pantalla

```javascript
cuando_hace_click_en_la_pantalla(x: number, y: number, evento) {
  this.impulsar(0, 10);
  this.pilas.reproducir_sonido("salto-corto");
}
```
### Impulsar a la izquierda cuando colisiona

```javascript
cuando_colisiona(otro_actor: Actor) {
 this.impulsar(0,-10);
 }
```
### Explotar cuando comienza una colisión con un disparo laser

```javascript
cuando_comienza_una_colision(otro_actor: Actor) {
 if (otro_actor.tiene_etiqueta("laser")) {
 let explosion = this.pilas.clonar("explosion");
 explosion.x = this.x;
explosion.y = this.y;
 }
 }
```
### ¿Qué tipos de colisiones detecta Pilas Engines?


Hay 3 instantes muy importantes cuando se producen colisiones:
Cuando se detecta el contacto inicial.
 Cuando los dos actores permanecen en contacto prolongado. Por ejemplo cuando un actor se posa sobre una plataforma.
El instante en donde la colisión desaparece porque los actores dejan de estar en contacto. Por ejemplo cuando un actor posando sobre una plataforma salta y deja de estar en contacto.
Para distinguir estos casos pilas llamará a las tres funciones de forma diferente. Este es un ejemplo de cómo se declaran esas funciones en el código de un actor:
```javascript
 cuando_comienza_una_colision(actor: Actor) {
 if (actor.etiqueta === "moneda") {
 this.pilas.reproducir_sonido("moneda");
 actor.eliminar();
 }
 }
 cuando_se_mantiene_una_colision(actor: Actor) {}
 cuando_termina_una_colision(actor: Actor) {}
```
### ¿Cuál es la diferencia entre cuando comienza una colisión y cuando colisiona?

El método cuando_comienza_una_colision(otro_actor: Actor) se invoca si entran en contacto dos actores con figuras no dinámicas o uno con figura dinámica y otro con figura no dinámica.
Mientras que cuando_colisiona(actor: Actor) se invoca cuando colisionan actores con figuras gaseosas o sensor.

### Cuando colisiona, eliminar al otro actor.

```javascript
cuando_comienza_una_colision(otro_actor: Actor) {
otro_actor.eliminar();
}
```
### Cuando colisiona, emitir un mensaje y eliminar si es enemigo.

```javascript
cuando_comienza_una_colision(otro_actor: Actor) {
this.decir("He colisionado con actor de etiqueta: " + otro_actor.etiqueta);
if (otro_actor.etiqueta == "enemigo") {
this.eliminar();
}
}
```
### Cuando colisiona, explotar.

```javascript
cuando_colisiona(actor: Actor) {
this.eliminar();
let explosion = this.pilas.actores.explosion();
explosion.x = this.x;
explosion.y = this.y;
}
```
### Reproducir sonido al comenzar

```javascript
iniciar() {
this.reproducir_sonido("moneda");
// Otras opciones:
//this.reproducir_sonido("laser");
//this.reproducir_sonido("salto-largo");
//this.reproducir_sonido("salto-corto");
}
```
### ¿Cómo funcionan las colisiones en Pilas Engine?

Para que un actor reaccione a las colisiones o se mueva como un objeto físico tenemos que activarle una figura desde las propiedades del actor.
En el panel de propiedades vas a ver una sección llamada Simulación Física y dentro de esa sección una propiedad llamada Figura
Si esa propiedad tiene el valor ninguna, el actor no podrá colisionar ni moverse usando el botón de física, para la computadora será solamente una imagen a mostrar en la pantalla.
Si la propiedad tiene el valor círculo o rectángulo veremos que el actor tendrá una forma y tamaño en color verde
### ¿Qué hace la propiedad Dinámica en un actor?

La propiedad dinámica puede tener los valores si y no. Una figura con dinámica=si rebotará y se moverá de acuerdo a la aceleración gravitatoria del escenario.
Si la figura tiene la propiedad dinamica=no el actor quedará rígido sin moverse ni reaccionar a la aceleración gravitatoria. Esto es ideal para hacer paredes, plataformas u obstáculos del escenario que no queremos que se muevan por ningún motivo.

### ¿Qué hace la propiedad Gaseoso?


La propiedad ¿Es gaseoso? se utiliza para hacer que un actor se comporte como un fantasma, y que ninguna figura pueda chocarla o chocar a otros actores.

### Desactivar clicks de un actor al iniciar

```javascript
iniciar() {
this.desactivar_clicks();
}
```
### Fijar en la pantalla para que no se mueva con la cámara

```javascript
iniciar() {
this.fijo = true;
}
```
### ¿QUé hace la propiedad Z de un actor?

Determina qué tan adelante o atras está el actor respecto de otros. Un valor negativo indica que está delante y uno positivo o más grande indica que está más lejos. Así, un actor con Z=10 estará detrás que otro con Z=5
