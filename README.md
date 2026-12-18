# ProyectoDeGradoIAShooter

Videojuego de disparos en Unity con un compañero controlado por inteligencia artificial.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Implementación de un agente inteligente colaborativo usando técnicas de inteligencia artificial en un videojuego shooter |
| Autores | Michael Stivens Palacios, Luis Alberto Romero |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2021 |
| Repositorios del trabajo | [C16-ProyectoDeGradoIAShooter](https://github.com/cardel-trabajos-de-grado/C16-ProyectoDeGradoIAShooter): proyecto de Unity |
| Repositorio original | [Lr0212/ProyectoDeGradoIAShooter](https://github.com/Lr0212/ProyectoDeGradoIAShooter) |

## De qué trata

El trabajo implementa un agente que colabora con el jugador en un videojuego de disparos. El compañero puede moverse, girar, disparar a los enemigos y curar. El repositorio contiene el juego y el código de varias técnicas para controlar a ese compañero, con escenas de entrenamiento separadas.

## Cómo funciona

**Entorno.** `GridAI.cs` divide el espacio en una rejilla de nodos y la convierte en números, que son las entradas de los agentes.

**Algoritmo evolutivo.** Sigue el método NEAT: una población de redes neuronales cambia de pesos y de estructura, y se agrupa en especies. La red elige entre ocho acciones: cuatro desplazamientos, dos giros, disparar y curar. Los valores iniciales del código son:

| Parámetro | Valor |
|---|---|
| Tamaño de la población | 100 |
| Tasa de mutación | 0,01 |
| Probabilidad de cruce | 0,4 |
| Tiempo de prueba por individuo | 60 segundos |
| Puntos por eliminación | 2 |
| Puntos por curación | 5 |

**SARSA.** La carpeta `Sarsa/` tiene una red neuronal, un compañero y un controlador que alterna entre navegación y combate. Incluye también un agente con tabla Q.

**Colonia de hormigas.** `ACO.cs` crea hormigas que recorren la rejilla y escogen el siguiente nodo según las feromonas y la distancia.

**Búsqueda de rutas.** `Pathfinding.cs` encuentra el camino entre dos puntos de la rejilla a partir del costo de cada nodo.

`GenerarLogs.cs` exporta los registros del entrenamiento en CSV o TXT.

## Tecnologías

Unity 2019.4.15 y C#.

## Estructura del repositorio

Todo el proyecto está en la carpeta `Reconstruccion/`.

| Ruta | Contenido |
|---|---|
| `Assets/Scenes/` | Escenas del juego y de entrenamiento |
| `Assets/Scripts/Evolutivo/` | Algoritmo evolutivo y su compañero |
| `Assets/Scripts/Sarsa/` | SARSA, red neuronal y tabla Q |
| `Assets/Scripts/Player/`, `Enemy/`, `Managers/` | Jugador, enemigos, puntaje y pausa |
| `Assets/Prefabs/`, `Models/`, `Audio/` | Recursos del juego |
| `Library/` | Caché generada por Unity |

Las escenas principales son `base`, `Evolutivo`, `AlgoritmoSarsa` y `entrenarSarsa`. Hay tres más de entrenamiento y una llamada `resultadoPractica`.

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

1. Instalar Unity 2019.4.
2. Abrir la carpeta `Reconstruccion/` como proyecto.
3. Cargar una escena de `Assets/Scenes/` y ejecutarla.

Faltan las carpetas `ProjectSettings/` y `Packages/`. Unity las crea con valores por defecto, de modo que etiquetas, capas, controles y paquetes pueden requerir ajustes.

## Limitaciones

- Parte de SARSA está sin terminar: el ajuste de la tabla Q para los pasos intermedios y la ejecución de la red aparecen comentados o vacíos.
- `CompanionDeterminista.cs` solo tiene la estructura de la clase.
- El repositorio no guarda registros ni resultados que permitan comparar las técnicas.

## Licencia

El repositorio no declara licencia. La fuente Luckiest Guy incluye la suya en `Assets/Fonts/LuckiestGuy/`.
