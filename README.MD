## ¿Qué es esto?

MUCHO CÓDIGO es un sitio web para aprender informática sin morir de aburrimiento a mitad de camino. El objetivo principal es invitarte a ver la informática como una ciencia en la cual vos podés jugar y crear proyectos de todo tipo.

Por supuesto que cuando digo "jugar", no me refiero a conectarse a Steam y empezar a tirar tiros. Me refiero a plantear desafíos o acertijos o problemas (o como quieras llamarlos) que pueden resolverse mediante alguna rama de la informática —en la mayoría de los casos, mediante la programación— y finalmente hallar la solución.

Acá vas a encontrar desde resúmenes de materias hasta problemas para nada académicos, cuyo objetivo principal es invitarte a aprender informática, pero haciendo cosas probablemente más interesantes, divertidas y desafiantes que los ejercicios de la facultad —o al menos eso espero.

Espero que te guste la página :)

Este es el link: https://matias-f-g.github.io/muchocodigo/


## ¿Para quiénes?

Si bien el sitio web se encuentra disponible para cualquier ser humano, está particularmente dirigido a quienes estudian (o están pensando en estudiar) informática en la Universidad Nacional de La Plata (UNLP).


## ¿Por qué y cómo lo hice?

A lo largo del 2025 fui escribiendo diversos programas, por distintas razones. Casi siempre en Pascal, porque es el lenguaje que estudiamos en el primer año de la carrera. Según el caso, buscaba más o menos documentación, pero para estas cosas nunca usé IA. Todos esos programas los hice de forma muy artesanal: por lo general la estrategia era traducir algoritmos que uno usa en la "vida real" al lenguaje de la compu.

Después me pareció que estaría bueno compartirlos y que más gente pueda sumar programas parecidos, y que la mejor manera de hacerlo era creando una página web, ya que es un formato muy accesible. La desventaja es que hay que laburar a pleno con HTML, CSS y JS (lenguajes que todavía no manejo bien), pero bueno, todo lo que tiene que ver con el desarrollo web se lo encargué a la IA (principalmente usé Claude, Gemini y ChatGPT). Básicamente le pedí que traduzca los programas que ya tenía hechos en Pascal a esos lenguajes más modernos, y fui supervisando el proceso para que no le sume muchos bugs en el camino.

A partir del 2026, el lenguaje base pasó a ser Python, y para algunos proyectos (donde el desafío de programar no me parece que sea lo más relevante) uso IA; en tales casos, lo dejo aclarado en algún comentario.


## ¿Cómo participar?

La idea es que la página siga sumando nuevos desafíos y nuevas soluciones a los desafíos ya existentes, así que si hiciste algo de eso y querés compartirlo, hay dos maneras de hacerlo.

### Opción 1: con GitHub (pull request)

1. **Hacé un fork del repo.** Entrá a [https://github.com/matias-f-g/muchocodigo](https://github.com/matias-f-g/muchocodigo) y tocá el botón **Fork** (arriba a la derecha). Eso crea una copia del proyecto en tu cuenta.

2. **Clonate tu fork** en tu compu (reemplazá `TU-USUARIO` por tu usuario de GitHub):
   ```bash
   git clone https://github.com/TU-USUARIO/muchocodigo.git
   cd muchocodigo
   ```

3. **Creá una rama nueva** para tu aporte, con un nombre que lo describa:
   ```bash
   git checkout -b mi-desafio
   ```

4. **Agregá tu aporte.**
   - Para agregar un desafío (sin su solución), simplemente tenés que agregar texto en el archivo `desa/todo.html`.
   - Si hiciste un programa en, por ejemplo, Pascal o Python, el archivo original va en la carpeta de su lenguaje (`pas`, `py`, etc.).
   - Si lo que agregás es la solución a un **desafío**, el `.html` va en la carpeta `desa`, y tenés que agregar el link en `desa/desafios.html`. Si necesita un archivo JS, ese va en la carpeta `js`.
   - Si lo que agregás es algo de **la facu**, la idea es la misma: el `.html` va en la carpeta `facu` y el link se agrega en `facu/facu.html`.

   Una vez que hayas agregado tus cosas, chequeá que todo funcione correctamente abriendo el `.html` en tu navegador. ¡Y no te olvides de indicar que vos sos el autor o la autora!

5. **Guardá los cambios:**
   ```bash
   git add .
   git commit -m "Agrego desafío: nombre de tu desafío"
   ```

6. **Subí la rama a tu fork:**
   ```bash
   git push origin mi-desafio
   ```

7. **Abrí el pull request.** Entrá a tu fork en GitHub: te va a aparecer un botón **Compare & pull request**. Tocalo, escribí una breve descripción de lo que agregaste y enviá el pedido.

8. **Esperá mi respuesta.** Voy a revisar el pull request. Puede que te deje comentarios o te pida algún ajuste; si es así, hacé los cambios en tu misma rama, repetí los pasos 5 y 6, y el pull request se actualiza solo. Cuando esté todo bien, lo acepto y tu aporte pasa a formar parte de la página.


### Opción 2: por mail

Si no usás GitHub, no pasa nada: escribime a **matuchitofg@gmail.com**. Lo ideal sería que me pases un archivo .html (con o sin su .js) ya armado para que lo suba, o que me pases el link de tu página. Si lo tenés en algún lenguaje extraño que no funciona bien en internet, puedo intentar adaptarlo al formato mencionado.

Desde ya, agregaría en alguna parte que vos sos el autor o la autora del desafío.

Ojalá te sumes ;)


## Licencia

El código de este repositorio está bajo licencia MIT (podés ver el texto completo en el archivo `LICENSE`). Si enviás un aporte, ya sea por pull request o por mail, también se publicará bajo esa misma licencia.


## ¿Por qué escribo tanto?

Porque esto es

![MUCHO CÓDIGO](/img/favicon.png)
