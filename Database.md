# User
Es un modelo que hereda de AbstractUser y agrega un campo last_login adicional para registrar la última vez que el usuario inició sesión en el sitio web. También tiene un método get_all_actions que recupera las últimas 10 acciones realizadas por cualquier personaje perteneciente al usuario.

# Season
Es un modelo que registra la temporada del juego con detalles como el momento en que comienza y termina, el tiempo entre recargas, la última fecha y hora de recarga. También tiene un método time_until_next_recharge que calcula cuánto tiempo falta para la próxima recarga.

#Character
Es un modelo que registra a cada personaje en el juego, incluyendo su dueño (el usuario que lo creó), la temporada en la que se encuentra, su apodo/nickname, los puntos de vida, mana, nivel y experiencia.
   
# Action
Es un modelo que representa las acciones que pueden realizar los personajes en el juego. Tiene un nombre, una categoría (defensiva, ofensiva o pasiva), puntos de mana necesarios, tasa de éxito, experiencia ganada, daño infligido y salud restaurada.
   
# ActionLog 
Es un modelo que registra cada acción realizada por un personaje en el juego, quién la realizó, a quién se dirigió, la acción específica, si tuvo éxito y el momento en que se llevó a cabo.
   
# Log
Es un modelo que registra los registros de diferentes tipos de mensajes (información, advertencia, error, fatal o SQL) junto con la fecha y hora actual, el usuario que los generó, un mensaje en sí mismo y, opcionalmente, un documento y un número de línea.