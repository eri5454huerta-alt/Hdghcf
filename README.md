# Batalla de Bots 3D - salto, agacharse y colisiones mejoradas

Cambios:
- Botón SALTAR en celular.
- Botón AGACHAR / LEVANTAR en celular.
- Espacio para saltar en computadora.
- C para agacharse/levantarse.
- Al agacharse:
  - baja la cámara;
  - reduces velocidad;
  - sigues pudiendo apuntar y disparar.
- Salto con gravedad y aterrizaje según la altura del terreno.

Colisiones de balas mejoradas:
- Un único raycast revisa paredes, árboles, rocas, cajas, terreno y enemigos.
- La primera cosa que toca la bala detiene el disparo.
- Si una pared está delante del bot, la bala pega en la pared.
- El terreno también detiene disparos.
- Se conserva el efecto visual de impacto.

Reemplaza en GitHub:
- index.html
- style.css
- game.js
