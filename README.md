# ThrowingPizza

Prototipo de Unity (abril de 2023), con Unity 2020.3.47f1. Controlas a un personaje en un campo visto desde arriba y lanzas pizzas con la barra espaciadora a los animales que aparecen por el borde del mapa. La escena se llama `Prototype 2` y usa la `Course Library` de Unity, así que parte de un ejercicio de los cursos de Unity Learn.

## Qué hay

- `PlayerController.cs`: movimiento y giro con el teclado, límites del mapa y lanzamiento de proyectiles con la barra espaciadora.
- `SpawnManager.cs`: genera animales al azar cada 1,5 segundos.
- `MoveForward.cs`: mueve hacia delante proyectiles y animales.
- `DetectCollisions.cs`: al chocar un proyectil con un animal, destruye a los dos.
- `DestroyOutOfBounds.cs`: borra los objetos que salen del mapa.
- `FollowPlayer.cs`: cámara que sigue al jugador desde arriba.

No lo he ejecutado desde aquí: Unity no está disponible en mi entorno de revisión, así que no he comprobado que abra y funcione.

## Cómo abrirlo

Abre la carpeta con Unity Hub usando la versión 2020.3.47f1 (u otra 2020.3 compatible) y carga la escena `Assets/Scenes/Prototype 2.unity`.

## Licencia

Mis scripts de `Assets/Scripts` son MIT, ver [LICENSE](LICENSE). Los recursos de `Assets/Course Library` son de Unity Technologies y se rigen por sus propias condiciones.

---

# ThrowingPizza (English)

A Unity prototype (April 2023), made with Unity 2020.3.47f1. You control a character in a top-down field and throw pizzas with the space bar at animals that appear at the edge of the map. The scene is called `Prototype 2` and uses Unity's `Course Library`, so it starts from an exercise of the Unity Learn courses.

## What's inside

- `PlayerController.cs`: keyboard movement and turning, map limits and projectile launching with the space bar.
- `SpawnManager.cs`: spawns random animals every 1.5 seconds.
- `MoveForward.cs`: moves projectiles and animals forward.
- `DetectCollisions.cs`: when a projectile hits an animal, destroys both.
- `DestroyOutOfBounds.cs`: removes objects that leave the map.
- `FollowPlayer.cs`: a camera that follows the player from above.

I have not run it from here: Unity is not available in my review environment, so I have not checked that it opens and works.

## Opening it

Open the folder with Unity Hub using version 2020.3.47f1 (or another compatible 2020.3) and load the scene `Assets/Scenes/Prototype 2.unity`.

## License

My scripts in `Assets/Scripts` are MIT, see [LICENSE](LICENSE). The assets in `Assets/Course Library` belong to Unity Technologies and are governed by their own terms.
