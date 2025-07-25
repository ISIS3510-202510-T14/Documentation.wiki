<html><head></head><body><h3>Medidas de seguridad implementadas en <code inline="">api/</code> (agrupadas por categoría)</h3>
<blockquote>
<p><strong>Nota</strong>: casi todas las rutas están decoradas con <code inline="">@limiter.limit</code>, <code inline="">@login_required</code> y/o wrappers de manejo de errores. Solo se mencionan una vez por categoría para evitar repeticiones.</p>
</blockquote>
<hr>
<h4>1. Seguridad de sesión y cookies</h4>

Mecanismo | Implementación
-- | --
Clave secreta robusta | SECRET_KEY = os.environ.get("SECRET_KEY") or secrets.token_hex(32)
Cookies seguras | SESSION_COOKIE_SECURE, SESSION_COOKIE_HTTPONLY, REMEMBER_COOKIE_HTTPONLY, SESSION_COOKIE_SAMESITE (Lax por defecto)
Protección de sesión reforzada | SESSION_PROTECTION = "strong"
Tiempo de vida limitado | PERMANENT_SESSION_LIFETIME configurable (4 h por defecto)
Redirección a HTTPS | Middleware enforce_https cuando SESSION_COOKIE_SECURE es True
Eliminación de banner del servidor | Sobrescritura de WSGIRequestHandler y cabecera Server


<p>Todas las reglas usan <strong>Flask‑Limiter</strong> con claves dinámicas (<code inline="">get_remote_address</code> o IDs de sesión).</p>
<hr>
<h4>5. Validación y sanitización de entrada</h4>
<ul>
<li>
<p><strong><code inline="">bleach</code></strong>: <code inline="">sanitize_html</code>, <code inline="">sanitize_text</code>, <code inline="">sanitize_message</code> (limita tags a <code inline="">[b,i,u,em,strong,br]</code> o ninguno, corta longitud).</p>
</li>
<li>
<p><strong>Longitudes máximas</strong>: impuestas en texto, títulos, bios, contraseñas, etc.</p>
</li>
<li>
<p><strong>Parámetros SQL ALWAYS parametrizados</strong> (<code inline="">%s</code>) → evita inyección.</p>
</li>
<li>
<p><strong><code inline="">parse_int</code></strong>: conversión segura de IDs numéricos.</p>
</li>
</ul>
<hr>
<h4>6. Protección frente a contenido y abuso</h4>
<ul>
<li>
<p><strong>Tamaño y cantidad de archivos</strong>: límites para imágenes/perfiles (5 MB), imágenes de posts (3 unidades, 5 MB), videos (50 MB, 60 s) y reports.</p>
</li>
<li>
<p><strong>Filtros de duplicados/spam</strong>:</p>
<ul>
<li>
<p>Mensajes: bloqueo si los últimos 5 son idénticos.</p>
</li>
<li>
<p>Comentarios: bloqueo si repite contenido o se publica dentro del cool‑off.</p>
</li>
</ul>
</li>
<li>
<p><strong>Bloqueo de usuarios</strong> (<code inline="">user_blocks</code>) y comprobaciones antes de amigos, mensajes, vistas de perfil o chats.</p>
</li>
<li>
<p><strong>Moderación</strong>: sistema de reports y suspensión de cuentas; los moderadores pueden banear/unbanear, ocultar contenido, etc.</p>
</li>
</ul>
<hr>
<h4>7. Seguridad en transporte y CORS</h4>
<ul>
<li>
<p><strong>CORS restringido</strong>: orígenes permitidos configurables (<code inline="">CORS_ORIGINS</code>), métodos limitados.</p>
</li>
<li>
<p><strong>Enlaces y cargas</strong>: Cloudinary configurado con <code inline="">secure=True</code> para obtener URLs HTTPS.</p>
</li>
</ul>
<hr>
<h4>8. Endurecimiento de cabeceras y errores</h4>
<ul>
<li>
<p>Se elimina la cabecera <strong>Server</strong> y versiones de Gunicorn.</p>
</li>
<li>
<p><code inline="">handle_exception</code>, <code inline="">safe_route</code>, <code inline="">safe_socket_event</code> devuelven errores genéricos&nbsp;500 sin detalles internos.</p>
</li>
</ul>
<hr>
<h4>9. Concurrencia y consistencia</h4>
<ul>
<li>
<p>Uso extensivo de <strong><code inline="">SELECT … FOR UPDATE</code></strong> y transacciones para:</p>
<ul>
<li>
<p>Contadores de intentos</p>
</li>
<li>
<p>Créditos y recompensas</p>
</li>
<li>
<p>Relaciones de amistad / bloqueos</p>
</li>
<li>
<p>Administración de grupos (evitar pérdida de admin único)</p>
</li>
</ul>
</li>
<li>
<p>Esto mitiga <strong>race conditions</strong> y mantiene invariantes de negocio.</p>
</li>
</ul>
<hr>
<h4>10. Otras prácticas</h4>
<ul>
<li>
<p><strong>Gestión de créditos</strong> para sobrepasar límites bajo control.</p>
</li>
<li>
<p><strong>Variables de entorno</strong> para toda credencial (DB, EmailJS, Cloudinary).</p>
</li>
<li>
<p><strong>Separación de roles</strong> en blueprints (<code inline="">auth</code>, <code inline="">posts</code>, <code inline="">chat</code>, etc.) facilita trazabilidad.</p>
</li>
<li>
<p><strong>Logs</strong>: se registran excepciones pero nunca se devuelve stack‑trace al cliente.</p>
</li>
</ul>
<hr>
<h3>Conclusión</h3>
<p>La base de código aplica múltiples capas de defensa (<em>defense‑in‑depth</em>):</p>
<ol>
<li>
<p><strong>Seguridad de sesión y transporte</strong></p>
</li>
<li>
<p><strong>Autenticación robusta + políticas de contraseña y CAPTCHA</strong></p>
</li>
<li>
<p><strong>RBAC y filtrado fino de permisos</strong></p>
</li>
<li>
<p><strong>Rate‑limiting y bloqueo progresivo contra fuerza bruta y spam</strong></p>
</li>
<li>
<p><strong>Validación/sanitización exhaustiva de datos</strong></p>
</li>
<li>
<p><strong>Restricción de carga de archivos y tamaños</strong></p>
</li>
<li>
<p><strong>Gestión de suspensiones, bloqueos y reports</strong></p>
</li>
<li>
<p><strong>Endurecimiento de cabeceras, HTTPS y ocultación de detalles de servidor</strong></p>
</li>
<li>
<p><strong>Control de concurrencia y consistencia transaccional</strong></p>
</li>
</ol>
<p>Estas medidas combinadas reducen significativamente la superficie de ataque y protegen tanto la confidencialidad de la sesión como la integridad y disponibilidad del sistema.</p></body></html>