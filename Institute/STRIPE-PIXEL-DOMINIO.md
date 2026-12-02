# Stripe, píxel de Meta y dominio: qué crear y qué pasarme

Al final de cada parte dice **qué me tienes que pasar**. No me pases nunca claves secretas (`sk_…` o `rk_…`): esas van solo en Apps Script.

---

## 1. Stripe (cobro por API)

No hay que crear productos ni enlaces de pago: el Apps Script crea cada cobro con el total exacto.

Lo único que necesitas en Stripe es una **clave restringida**. Se guarda en el Apps Script y no se comparte. Los pasos están en `Apps Script/INSTRUCCIONES.md`, sección 7.

### Lo que deben aprobar las jefas
- **Las mejoras con abono:** pagar solo la diferencia durante 30 días; en el Básico, mientras no haya empezado a llenar sus datos.
- **El Plan Éxito en dos pagos de $2,500:** el segundo se cobra solo a los 30 días, a la misma tarjeta.
- **La Triple Garantía:** NOTAS-LT.md, #9, y el monto de $100.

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
