# Omi Chatbot (plugin GLPI)

Asistente de chat "Omi" para Omint TI. Aparece en todos los módulos de GLPI, guía al usuario por el árbol de categorías ITIL y crea tickets reales con el usuario logueado como solicitante. Guarda el historial de conversaciones.

- Clave del plugin: `omichatbot`
- Versión actual: 1.2.1
- Compatibilidad: GLPI 11.0.x (el código también contempla 10.0.x, pero no es lo que se distribuye)
- Distribución: plugin privado de GLPI Cloud (Teclib), vía Marketplace con `plugin.xml` alojado en este repo

## Qué hace

1. Muestra un botón flotante (logo de Omi) en todas las pantallas.
2. El usuario elige una categoría navegando el árbol real de `glpi_itilcategories` (solo las visibles en interfaz simplificada), o escribe su problema en texto libre.
3. Con texto libre, el servidor llama a Azure OpenAI para elegir la categoría más específica.
4. Si el usuario no resuelve el problema, Omi crea el ticket (tipo solicitud) con la categoría y la descripción.
5. Cada mensaje se guarda en `glpi_plugin_omichatbot_history`.
6. El chat se mantiene al cambiar de módulo (estado en `sessionStorage`).

## Estructura

```
omichatbot/
  setup.php                 versión, hooks, creación de tablas (install)
  hook.php
  inc/menu.class.php        menú "Omi Chatbot" bajo Complementos (solo con permiso de configuración)
  inc/historylog.php        historial escrito por el servidor y límite de uso de la IA
  public/js/omichatbot.js   widget (GLPI 11 solo sirve estáticos desde public/)
  public/js/omi.png
  ajax/categories.php       árbol de categorías (lee de la base con la sesión del usuario)
  ajax/create_ticket.php    crea el ticket (POST, JSON)
  ajax/ask.php              clasifica texto libre con Azure OpenAI / Ollama (servidor)
  ajax/config.php           configuración activa para el widget
  ajax/log.php              guarda el historial
  front/config.php          pantalla de configuración (general + por módulo)
  front/history.php         pantalla del historial
  front/modules.php
```

## Tablas

- `glpi_plugin_omichatbot_configs`: configuración general (activo, bienvenida, Azure OpenAI, Ollama).
- `glpi_plugin_omichatbot_moduleconfigs`: overrides por módulo (activo, mensaje, prompt extra).
- `glpi_plugin_omichatbot_history`: mensajes del chat. Se borra al desinstalar el plugin.
- `glpi_plugin_omichatbot_usage`: contador de consultas a la IA por usuario y hora (límite configurable, 30 por defecto).

## Configuración

Complementos > Omi Chatbot > Configuración general:

- Azure OpenAI: endpoint (debe ser `https://`), deployment (por ejemplo `gpt-4.1-mini`) y API key. La clave se guarda cifrada con la clave de GLPI (`GLPIKey`, prefijo `enc:`) y nunca llega al navegador.
- Ollama: solo para pruebas locales. Si Azure está completo, se usa Azure.
- Si no hay IA configurada, Omi sigue funcionando con la navegación por botones.

Importante: la instancia necesita salida HTTPS a `*.openai.azure.com`.

## Instalación

- Preprod/producción (Teclib): Marketplace > Instalados, después instalar y activar.
- Local: copiar la carpeta `omichatbot` a `plugins/` de GLPI 11, instalar y activar desde Configuración > Complementos.

## Entorno local de desarrollo (Windows, XAMPP)

- GLPI 11 requiere PHP 8.2+ y MariaDB 10.6+ (XAMPP 8.3.x), con las extensiones `intl`, `gd`, `bcmath`, `mbstring`, `openssl`, `curl`, `mysqli` y `zip`.
- La raíz web debe ser la carpeta `public` de GLPI 11, con `mod_rewrite` activo.
- Si el instalador falla en "Generando claves de seguridad" (`openssl_pkey_new`): definir la variable de entorno `OPENSSL_CONF` apuntando a `apache\conf\openssl.cnf` y reiniciar XAMPP por completo.
- Para el desarrollo se usó un XAMPP aparte (`C:\xampp11`) con Apache en el puerto 8081 y MariaDB en el 3307, para convivir con el GLPI 10 anterior.

## Lecciones aprendidas

- GLPI 11 solo sirve archivos estáticos (JS, imágenes) desde `public/`. Los `ajax/` y `front/` siguen funcionando.
- El JS se carga a veces antes de que exista `document.body`: el widget espera `DOMContentLoaded`.
- No usar regex literales ni emojis en el JS (problemas dentro de GLPI en versiones anteriores).
- Los POST necesitan el token CSRF (`meta[property="glpi:csrf_token"]`, header `X-Glpi-Csrf-Token`).
- En GLPI 11 `$AJAX_INCLUDE` no tiene efecto (genera un aviso); la 1.2.1 ya no lo usa.
- El plugin necesita su versión en `setup.php` actualizada para que GLPI invalide la caché del JS.

## Pendiente / sin verificar

- [ ] Probar de punta a punta en preprod con un usuario de prueba: categoría > crear ticket > historial.
- [ ] Verificar la creación del ticket en GLPI 11 (`create_ticket.php` se probó en GLPI 10).
- [ ] Verificar `ask.php` con Azure OpenAI real (no se probó con credenciales).
- [ ] Confirmar que el flujo de Logic App (clasificación automática de tickets) no pisa la categoría elegida por Omi.
- [ ] Búsqueda en la base de conocimiento para ayudar al usuario antes de crear el ticket (hoy los pasos sugeridos son genéricos).
- [x] Carpeta `js/` duplicada quitada en 1.2.1 (verificar que el widget sigue cargando).
- [ ] Revisión con el ruleset de phpcs de GLPI (`glpi-project/coding-standard`); no se ejecutó sobre este plugin.
- [ ] Textos pendientes de revisión de redacción y acentos (se evitaron tildes en el JS por compatibilidad).

## Publicar una versión nueva

1. Incrementar la versión en `setup.php`.
2. Generar `omichatbot-X.Y.Z.tar.gz` (con la carpeta `omichatbot/` en la raíz).
3. Crear un Release `vX.Y.Z` en GitHub y adjuntar el `.tar.gz`.
4. En `plugin.xml`, agregar un bloque `<version>` nuevo arriba, dejando los anteriores debajo.
5. Esperar la sincronización horaria de Teclib y actualizar desde Marketplace > Instalados (a veces queda desactivado: reactivarlo).

## Seguridad

- Informe de seguridad de Teclib sobre la 1.2.0 (2026-12-03): la 1.2.1 corrige la clave cifrada, el permiso y la categoría válida al crear tickets, las categorías por entidad, el límite de uso de la IA, el borrado por POST, el historial escrito por el servidor, el borrado del historial al desinstalar, la creación de tablas solo en la instalación y los handlers inline (CSP).
- Pendiente de ese informe (calidad): textos traducibles con `__()`, pantallas con plantillas Twig, mover la clase del menú a `src/` y textos neutros por defecto.

- No hay claves ni tokens en el código. La API key de Azure se guarda en la base, desde la pantalla de configuración.
- Todos los endpoints exigen sesión de GLPI iniciada.
- Este repositorio es público: no subir credenciales.
- El historial guarda lo que escribe el usuario, el resultado de la clasificación y el ticket creado, con el usuario y el id de conversación definidos por el servidor.
