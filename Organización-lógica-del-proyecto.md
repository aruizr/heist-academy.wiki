# Paredes
* Las paredes deben tener el modelo con un **Box Bollider** que encapsule el modelo. No usar **Mesh Colliders** que joden bastante el rendimiento.
* Las paredes deben estar en la layer _Walls_.
* Las paredes deben estar marcadas con el flag de _Static_.
* Como referencia ver cómo están montados los prefabs de paredes en Prefabs/Models/Walls.

![image](https://user-images.githubusercontent.com/63775929/171438162-51a05316-8ae8-4b04-953d-91a35e760343.png)

* Las paredes que tienen hueco de puertas deben tener los Box Colliders necesarios para que todo sea solido excepto el hueco de la puerta.

![image](https://user-images.githubusercontent.com/63775929/171438686-86893a47-02c8-4383-87c3-0e9451783965.png)

# Suelos
* Los suelos deben tener el modelo con un **Box Bollider** que encapsule el modelo. No usar **Mesh Colliders** que joden bastante el rendimiento.
* Los suelos deben estar en la layer _World_.
* Como referencia ver cómo están montados los prefabs de suelos en Prefabs/Models/Floors.

![image](https://user-images.githubusercontent.com/63775929/171440760-0bd8695e-f70a-4048-81c9-62aed3891cbd.png)

# Obstáculos

Todo objeto en el que el jugador puede esconderse y actúa como bloqueo de campo de visión del enemigo y no se mueve (expositores, mostradores, bancos, taquillas no interactuables, vallas) se considera obstáculo.

Un prefab de obstaculo debe tener dentro el prefab del modelo y el prefab de la logica.

