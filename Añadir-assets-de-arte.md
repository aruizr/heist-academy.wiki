1. Los prefabs que sean modelos de algún asset van en Prefabs/Models.
2. Crear una carpeta si no esta creada de la categoría de ese asset, por ejemplo si es una pared en Walls, si es un suelo en Floors, si es un objeto en Props.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63775929/170837526-5591dfa8-fa9a-4350-9496-4f2b2567471c.png">
</p>

3. Si hay más de un prefab para un tipo de asset (por ejemplo varias paredes de 3x4), crear una subcarpeta para cada tipo.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63775929/170837697-dacfca51-0d59-4d1f-93bc-28dc7081d92a.png">
</p>

4. En caso de tener que meter varios prefabs con el mismo modelo y distintas texturas (por ejemplo paredes rojas, azul y verdes), crear un prefab base con el modelo y una variante de ese prefab para sustituir la textura. De este modo en programación si tenemos que editar la logica de un prefab nos basta con tocar la base y todas sus variantes se sincronizan. Para crear una variante de un prefab hacer click derecho sobre el prefab y seleccionar Create/Prefab Variant.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63775929/170837988-97e30bf6-3fce-4fc6-a838-422a039cca7e.png">
</p>

5. Poner los nombres de los prefabs en inglés, separados por espacios si es más de una palabra y con la primera letra en mayúscula. Así mantenemos la consistencia de los nombres en todo el proyecto.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63775929/170838244-20dae633-fbef-47be-8956-c1f02805bd93.png">
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/63775929/170838319-a9e3785b-c31d-4155-9427-a3ab19a5842a.png">
</p>
