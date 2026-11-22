# Cambios realizados sobre el ZIP original de GitHub

Base: archivo `-postresya-web.zip` proporcionado por el equipo; **no** se reconstruyó la app desde cero.

- `Mobile/App.js`: conserva los componentes, catálogo, pantallas y funciones existentes; corrige registro de perfil en Firebase para no volver a escribir `creadoEn` en una actualización, mejora mensajes de error y comprueba la existencia de token en el flujo Google.
- `Mobile/firestore.rules`: reglas **reescritas** para colecciones reales `usuarios` y `pedidos`. Requieren que el cliente esté autenticado y que el creador del pedido sea el dueño; evitan autoasignación de rol admin, y restringen las modificaciones de un pedido a estado + historial mediante cuenta administradora.
- `Mobile/.env.example`: rellena solamente datos de proyecto conocidos (ID de proyecto y metadatos públicos); los valores faltantes se copian de la pantalla de Firebase.
- `Mobile/README.md`, `Mobile/GUIA_PASO_A_PASO.txt`: instrucciones y pruebas necesarias.
- `Mobile/docs/`: investigación editable y PDF de entrega.

**No se modificaron** los archivos de la web `src/`, `public/`, ni la raíz del repositorio. Tampoco se hizo un push a GitHub.

**Pendiente real**: completar `.env`, publicar las nuevas reglas, actualizar Expo SDK 54 a la versión que soporte Expo Go de tu iPhone (el lock del clon se conservó intacto para no inventar dependencias), instalar dependencias, probar con Firebase e integrar Google en la plataforma específica. El botón Google para iPhone necesita credenciales y redirección configurada; no está verificado como funcional.
