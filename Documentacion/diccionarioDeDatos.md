# Diccionario de datos

## Conjunto de entidades
|Entidad |Responsabilidad |Clave principal |
| --- | --- | --- |
|PLAYER |Identificar al jugador	| player_id
|GOAL_TEMPLATE |Definir las misiones reutilizables	| goal_template_id
|DAILY_GOAL |Guardar la misión asignada por día	| daily_goal_id
|ACTIVITY_LOG |Conservar las sesiones realizadas	| activity_id
|REWARD_LEDGER |Registrar recompensas concedidas	| reward_id


## Relaciones
- PLAYER 1:N DAILY_GOAL.
- PLAYER 1:N GOAL_TEMPLATE (para plantillas personalizadas; las globales no tienen propietario).
- GOAL_TEMPLATE 1:N DAILY_GOAL.
- DAILY_GOAL 1:N ACTIVITY_LOG.
- DAILY_GOAL 1:N REWARD_LEDGER.


## Modelo logico
|Entidad |Atributos principales|
| --- | --- |
|PLAYER |player_id, username|
|GOAL_TEMPLATE |goal_template_id, owner_player_id, name, unit, default_target, is_active, created_at, deactivated_at|
|DAILY_GOAL |daily_goal_id, player_id, goal_template_id, goal_date, target_value, unit, status, completed_at, closed_at|
|ACTIVITY_LOG |activity_id, daily_goal_id, quantity, performed_at, registered_at|
|REWARD_LEDGER |reward_id, daily_goal_id, reward_type, xp, attribute_points, created_at|

## restricciones
1. Las plantillas globales tendrán owner_player_id nulo.
2. Las plantillas personalizadas tendrán un propietario obligatorio.
3. Una plantilla inactiva no podrá utilizarse para crear nuevas misiones, salvo que primero se reactive.
4. Una plantilla no se eliminará físicamente si tiene historial asociado.
5. Las cantidades registradas deberán ser positivas.
6. Las recompensas base y adicionales no podrán duplicarse para una misma misión.
7. Los estados de las misiones deberán respetar sus reglas de transición.

## Estados de las misiones
- PENDING: todavía no comienza el día o no se ha registrado actividad.
- IN_PROGRESS: tiene actividad, pero no alcanza la meta.
- COMPLETED: alcanzó la meta.
- PARTIAL: terminó el día con progreso mayor que cero, pero insuficiente.
- FAILED: terminó el día sin ninguna actividad.