# ProyectoDeGradoIAShooter

Videojuego de disparos en Unity con un compañero controlado por inteligencia artificial.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Implementación de un agente inteligente colaborativo usando técnicas de inteligencia artificial en un videojuego shooter |
| Autores | Michael Stivens Palacios Gaviria, Luis Alberto Romero Castro |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2021 (la portada del documento dice 2020) |
| Repositorios del trabajo | [C16-ProyectoDeGradoIAShooter](https://github.com/cardel-trabajos-de-grado/C16-ProyectoDeGradoIAShooter): proyecto de Unity |
| Repositorio original | [Lr0212/ProyectoDeGradoIAShooter](https://github.com/Lr0212/ProyectoDeGradoIAShooter) |
| Página del trabajo | https://cardel.github.io/trabajos/c16.html |

## De qué trata

En los videojuegos de disparos, los personajes controlados por el computador suelen ser adversarios predecibles, y pocos se diseñan para cooperar. El trabajo se propuso desarrollar un agente que colaborara con el jugador, sobre el juego Survival Shooter de Unity. Para ello adaptó dos técnicas, NEAT y SARSA λ, y las entrenó en tres ambientes: uno de combate, uno de navegación y uno combinado.

El compañero puede moverse, girar, disparar a los enemigos y curar. El repositorio contiene el juego y el código de varias técnicas para controlar a ese compañero, con escenas de entrenamiento separadas.

## Cómo funciona

**Entorno.** `GridAI.cs` divide el espacio en una rejilla de nodos y la convierte en números, que son las entradas de los agentes.

**Algoritmo evolutivo.** Sigue el método NEAT: una población de redes neuronales cambia de pesos y de estructura, y se agrupa en especies. La red elige entre ocho acciones: cuatro desplazamientos, dos giros, disparar y curar. Los puntos se suman por moverse, acertar disparos, eliminar enemigos, curar y sobrevivir. Los valores iniciales del código son:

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

1. Instalar Unity 2019.4. El documento pide la versión 2019.4.29f1 o una posterior.
2. Abrir la carpeta `Reconstruccion/` como proyecto.
3. Cargar una escena de `Assets/Scenes/` y ejecutarla.

Faltan las carpetas `ProjectSettings/` y `Packages/`. Unity las crea con valores por defecto, de modo que etiquetas, capas, controles y paquetes pueden requerir ajustes.

## Resultados

El documento (capítulos 6 y 7) califica los resultados de infructuosos bajo las condiciones de entrenamiento que se usaron.

- **NEAT.** El puntaje mejoró de forma progresiva y se desaceleró después de la generación mil, en corridas de 300 y 5.000 generaciones. El agente entrenado no cumplió los objetivos esperados.
- **SARSA λ.** Los controladores de navegación y combate funcionaron con un entrenamiento limitado, de hasta 1.200 iteraciones. El controlador cooperativo no se implementó, porque no se encontró una medida adecuada para sus recompensas.
- **Comparación.** Los autores no contaron con datos suficientes para comparar las dos técnicas.

La conclusión es que el enfoque cooperativo superó el alcance del trabajo y que hace falta otra técnica de entrenamiento.

## Limitaciones

- El documento usa una tasa de mutación de 0,1 y una probabilidad de cruce de 0,5; los valores iniciales del código son 0,01 y 0,4.
- La colonia de hormigas está en el código, pero el documento no la menciona.
- Parte de SARSA está sin terminar: el ajuste de la tabla Q para los pasos intermedios y la ejecución de la red aparecen comentados o vacíos.
- `CompanionDeterminista.cs` solo tiene la estructura de la clase.
- El repositorio no guarda los registros del entrenamiento.

## Licencia

El repositorio no declara licencia. La fuente Luckiest Guy incluye la suya en `Assets/Fonts/LuckiestGuy/`.
