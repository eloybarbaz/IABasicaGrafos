# IABasicaGrafos

Modificaciones añadidas al proyecto IABasicaGrafos

## Descipción
Para este ejercicio se ha añadido una nueva escena y se ha modificado el script TanksWaypointsFollow.

Hemos usado de ejemplo base ña escena TanksWayPoints.

## Escena

Se ha añadido 4 nuevos puntos y se han modificado la posición de algunos de los ya creados.

## Funcionamiento

Para el nuevo funcionamiento hemos creado 4 nuevo puntos y los hemos asignado al array, luego hemos añadido en el otro array los links de los nuevos puntos y modificado algunos para adaptar los cambios.
Tambien hemos añadido un nuevo boton en el canvas para que no lleve a un nuevo punto (Military).

## Código

Dentro del código el mayor cambio fue añadir el método para el nuevo punto.

```csharp
public void GotoMilitary()
{
    graph.AStar(currentNode, waypoints[8]);
    currentWP = 0;
}

```