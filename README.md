# Pizza JAS Club

Aplicación web móvil del programa de fidelidad de Pizza JAS.

## Archivos
- `index.html`: portal del cliente (registro, inicio de sesión, puntos, visitas, premios, invitaciones, actividad y opiniones).
- `admin.html`: panel interno (búsqueda de clientes, validación de compras y confirmación de canjes).

## Tecnología
- HTML, CSS y JavaScript estáticos.
- Supabase Auth, Postgres, RLS y RPCs.
- Supabase JS SDK fijado a versión exacta.

## Seguridad
- Solo clave publicable de Supabase en el navegador; nunca service-role/secret key.
- El panel comprueba membresía y rol en `business_memberships`.
- Las compras y canjes se validan en funciones RPC protegidas por la base de datos.
- El cliente no puede confirmar canjes desde su portal.
- Las reseñas son voluntarias y no están condicionadas a una calificación positiva.

## Publicación
Publicar la raíz del repositorio en un sitio Netlify NUEVO e independiente. No conectar ni modificar los sitios existentes de Pizza JAS.
