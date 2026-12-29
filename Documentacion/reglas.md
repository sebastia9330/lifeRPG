# Primeras reglas del juego

1. Una misión puede tener múltiples registros de progreso.
2. Las metas pueden medirse en diferentes unidades.
3. Las recompensas se entregan al cumplir las condiciones definidas.
4. Los registros históricos no se modifican cuando cambia una meta futura.
5. El sistema puede recomendar ajustes de dificultad.
6. El usuario tiene control sobre sus objetivos.
7. Una recompensa no puede duplicarse por reintentos del sistema.

# Tabla formal de transiciones
|Estado actual|	Evento / condición|	Estado nuevo|
| --- | --- | --- |
|PENDING	|Actividad inferior a meta	|IN_PROGRESS|
|PENDING	|Primera actividad alcanza meta	|COMPLETED|
|PENDING	|Cierre sin actividad	|FAILED|
|IN_PROGRESS	|Alcanza meta	|COMPLETED|
|IN_PROGRESS	|Cierre con progreso insuficiente	|PARTIAL|
|COMPLETED	|Actividad adicional	|COMPLETED|
|PARTIAL	|Estado cerrado	|PARTIAL|
|FAILED	|Estado cerrado	|FAILED|