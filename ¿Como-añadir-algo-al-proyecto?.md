La rama principal (`master`) esta bloqueada para evitar que se suban commits que produzcan conflictos. Para añadir algo al proyecto seguir los siguentes pasos:
1. Abrir una issue describiendo qué aporta la modificación. Puede ser tanto añadir un asset de arte como arreglar algún bug de código como modificar un nivel del juego.
![image](https://user-images.githubusercontent.com/63775929/164508542-95567d3c-2e04-455c-8773-0d075305aba7.png)

---

![image](https://user-images.githubusercontent.com/63775929/164508764-f539246f-3893-4d22-8e96-f5114c4f854a.png)

---

![image](https://user-images.githubusercontent.com/63775929/164509166-2e94a08d-f848-492b-ba05-77cafdc29d07.png)
Las issues funcionan como tareas que una vez realizadas se cierran. En el menú de creación de la issue podeis añadir tanto la etiqueta del tipo de tarea (arte, diseño, feature, bug) como quién va a realizar la tarea. Esto le da visibilidad a todo el grupo de qué tipo de modificaciones sobre el proyecto va haciendo cada persona.
Cada issue puede tener más de una persona asignada (assignees) y más de una etiqueta (labels).
![image](https://user-images.githubusercontent.com/63775929/164510022-8bbb4ca6-d493-4060-b883-c27d62b75d7e.png)

2. Una vez creada la issue, entrar en ella y crear una rama de trabajo para esa issue.
![image](https://user-images.githubusercontent.com/63775929/164510736-a0df7df5-d0f7-451f-9672-ba28dedfbe0e.png)

---

![image](https://user-images.githubusercontent.com/63775929/164511031-d01f0785-b8a7-463f-b128-c673310649fc.png)
Si teneis GitHub desktop (muy recomendable) podeis seleccionar la opción para abrir la nueva rama desde github desktop.
<p align="center">
  <img src="https://user-images.githubusercontent.com/63775929/164511514-82d4ca43-0c36-43b2-8f28-2fdfa2a5313e.png">
</p>

Con esto ya tendreis la rama en local y ya podeis abrir el Unity y modificar lo que necesitéis.

![image](https://user-images.githubusercontent.com/63775929/164512822-5e63ef51-4c93-40a6-aae0-e6c726977cd7.png)

3. Una vez hechas las modificaciones al proyecto, los commits y haber hecho push de todos los cambios, es importante actualizar vuestra rama con todos los cambios que se hayan producido en la master mientras trabajabais en lo vuestro. Para ello hay que hacer un merge de la rama master con la vuestra.

![image](https://user-images.githubusercontent.com/63775929/164513479-49c4b858-2226-408e-a96b-909990a73a42.png)

---

<p align="center">
  <img src="https://user-images.githubusercontent.com/63775929/164514053-1d59583d-b886-4775-b9a3-c6302d498418.png">
</p>
En caso de que no se hayan producido cambios no os dejará hacer merge porque no hay cambios que añadir de la master.
<br/>
<br/>
4. Una vez hecho el merge con la master para añadir todos los cambios externos, toca añadir nuestros cambios a la master. Para ello hay que hacer un pull request:

![image](https://user-images.githubusercontent.com/63775929/164514957-516b6b7f-168c-4285-acd2-ac779de47e21.png)

Al pulsar el botón GitHub creará la pull request por tí en la web y te dirá si es posible hacer merge de tus cambios con la rama master, en caso de no haber hecho el paso 3 y tus cambios creen conflictos con lo que hay en la rama master, no te dejará hacer la pull request.

![image](https://user-images.githubusercontent.com/63775929/164516160-5d46f765-a393-4d02-aa3d-13e00887b11e.png)

5. Una vez creada la pull request, solo queda hacer merge y elimiar nuestra rama, ya que no sirve de nada tenerla ahí una vez hecho lo nuestro.
![image](https://user-images.githubusercontent.com/63775929/164516540-bb500b4e-3a56-4a39-8826-1f4799ce127b.png)

---

![image](https://user-images.githubusercontent.com/63775929/164516704-ace37a0b-8884-4c5d-8b09-cb6792a4f959.png)

---

![image](https://user-images.githubusercontent.com/63775929/164516966-2d8e9a39-3081-4103-a868-867f804d3fdb.png)

Si vamos a issues podemos observar que nuestra issue ya se ha cerrado automàticamente.

![image](https://user-images.githubusercontent.com/63775929/164517161-185507bc-8cc8-4280-a65c-c4596b617420.png)