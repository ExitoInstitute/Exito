# Stripe, píxel de Meta y dominio: qué crear y qué pasarme

Al final de cada parte dice **qué me tienes que pasar**. No me pases nunca claves secretas (`sk_…` o `rk_…`): esas van solo en Apps Script.

---

## 1. Stripe: 13 enlaces de pago (Payment Links)

Hazlo primero en **Modo de prueba**. Cuando todo funcione, repítelo en modo real.

### Por cada fila de la tabla
1. Ve a **Enlaces de pago → Nuevo**.
2. Crea el producto con el **nombre exacto** y el **precio** de la tabla (pago único, USD).
3. Agrega el Deed Transfer en las filas que dicen **sí**:
   1. Pulsa **Agregar productos opcionales** y elige **Deed Transfer** ($1,000).
   2. Activa **Permitir que los clientes ajusten la cantidad**, con un mínimo de 0 o 1 y un máximo de 20.
4. En **Opciones**, activa **Recopilar números de teléfono** y, si aparece, **Recopilar nombres**.
5. En **Página de confirmación**:
   1. Elige **No mostrar la página de confirmación: redirigir a tu sitio**.
   2. Pega `https://DOMINIO/gracias.html?plan=…&v=…` con el valor de la última columna.
   3. Cambia `DOMINIO` por el dominio real cuando lo tengamos.
6. Crea el enlace y copia la URL (`https://buy.stripe.com/…`).

| # | Nombre exacto del producto | Precio | Deed Transfer opcional | Redirigir a `gracias.html?…` |
|---|---|---|---|---|
| 1 | Plan Básico individual | $399 | sí | `plan=basico_individual&v=399` |
| 2 | Plan Básico pareja | $499 | sí | `plan=basico_pareja&v=499` |
| 3 | Plan VIP | $1,500 | sí | `plan=vip&v=1500` |
| 4 | Plan Éxito | $5,000 | sí (casas extra; la principal ya va incluida) | `plan=exito&v=5000` |
| 5 | Sesión privada con Esmeralda | $250 | no | `plan=sesion_250&v=250` |
| 6 | Deed Transfer | $1,000 (cantidad ajustable, 1 a 20) | no | `plan=deed_transfer&v=1000` |
| 7 | Mejora de Plan Básico a VIP | $1,101 | sí | `plan=mejora_vip&v=1101` |
| 8 | Mejora de Plan Básico pareja a VIP | $1,001 | sí | `plan=mejora_vip&v=1001` |
| 9 | Mejora de Plan VIP a Éxito | $3,500 | sí | `plan=mejora_exito&v=3500` |
| 10 | Plan VIP con abono de sesión | $1,250 | sí | `plan=vip_abono&v=1250` |
| 11 | Plan Éxito con abono de sesión | $4,750 | sí | `plan=exito_abono&v=4750` |
| 12 | Plan Éxito, primer pago de 2 | $2,500 | sí | `plan=exito_pago1&v=2500` |
| 13 | Plan Éxito, segundo pago de 2 | $2,500 | no | `plan=exito_pago2&v=2500` |

### Por qué importan los nombres
- **Filas 7 a 11:** el nombre tiene que incluir "Mejora" o "abono". Así, si alguien paga una mejora sin haber comprado antes, la hoja lo marca con "REVISAR" y el correo lo avisa.
- **Deed Transfer:** el nombre tiene que incluir "Deed". Así la hoja cuenta las propiedades.

### Qué me pasas
- Las **13 URLs** `https://buy.stripe.com/…`, con su número de fila. Son públicas: se pueden mandar por aquí.
- El enlace 13 (segundo pago) no va en la web: el equipo se lo manda al cliente 30 días después del primero.

### Lo que deben aprobar las jefas
- **Las mejoras con abono:** pagar solo la diferencia durante 30 días, y en el Básico, mientras no haya empezado a llenar sus datos.
- **La Triple Garantía:** el texto está en NOTAS-LT.md (#9). Hay que decidir también el monto de $100.

---

## 2. Píxel de Meta

1. Entra a **business.facebook.com → Administrador de eventos → Conectar orígenes de datos → Web**.
2. Nombre: `Éxito Institute web`. Elige **Meta Pixel** y pulsa **Conectar**.
3. Cuando pregunte cómo instalarlo, elige **Instalar el código manualmente**. No hace falta copiar el código: ya está en todas las páginas.
4. Copia el **identificador del píxel** (un número de 15 o 16 dígitos).
5. **Verifica el dominio** (cuando ya lo tengas):
   1. Ve a **Configuración del negocio → Seguridad de la marca → Dominios → Agregar**.
   2. Elige **Etiqueta meta**.
   3. Copia la línea `<meta name="facebook-domain-verification" content="…">`.

### Qué me pasas
- El **identificador del píxel**.
- La **etiqueta meta** de verificación.

Las pongo en todas las páginas. El píxel solo se activa si la persona acepta cookies, como pide California.

---

## 3. Dominio y Hostinger

### Qué me pasas
1. **El dominio de la web.** Tu correo usa `eexitoinstitute.com`: ¿la web va en ese dominio, en otro o en una parte de él (ej. `eexitoinstitute.com/livingtrust`)?
2. **Qué plan de Hostinger tienes** (Web Hosting, Business, Cloud…) y si el dominio ya apunta a Hostinger.

### Qué hago yo con eso
- Cambio `https://DOMINIO` en las páginas, `sitemap.xml`, `robots.txt` y las redirecciones de Stripe.
- Te dejo una carpeta lista para subir. Tú la subes a `public_html` desde el **Administrador de archivos** de Hostinger, o yo te guío paso a paso.
- Revisamos que el **SSL (https)** esté activo. En Hostinger es gratis y se activa en **Seguridad → SSL**.
