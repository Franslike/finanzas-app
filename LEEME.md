# Mis Finanzas: PWA para iPhone (hecha desde Windows)

App web de presupuesto 50/30/20 y plan de ahorro, pensada para manejar sueldo en Bs y tasa del dólar.
No necesita Mac, ni App Store, ni suscripción. Tus datos se guardan solo en tu teléfono.

## Archivos
```
mis-finanzas/
├── index.html             ← toda la app (HTML + CSS + JS)
├── manifest.webmanifest   ← nombre e ícono de la app
├── sw.js                  ← permite abrirla sin internet
└── icons/                 ← íconos (puedes reemplazarlos por los tuyos)
```

## 1. Probarla en Windows
Haz doble clic en `index.html` y se abre en Chrome o Edge. Para verla como en el teléfono:
F12 → ícono de celular (Ctrl+Shift+M) → elige "iPhone 14".

### Datos de prueba
Para ver la app llena, en el asistente inicial toca **"Probar con datos de ejemplo"**, o ve a
Ajustes → **🧪 Cargar datos de prueba**. Carga 4 cuentas (Banco de Venezuela, Provincial, Bancamiga,
Binance) con movimientos de noviembre y diciembre. Para empezar con tus datos reales: Ajustes → Borrar todos los datos.

## 2. Publicarla gratis (necesita HTTPS para funcionar como app)

**Opción A: Netlify Drop (la más rápida, 2 minutos)**
1. Entra a https://app.netlify.com/drop y crea una cuenta gratis.
2. Arrastra la carpeta `mis-finanzas` completa a la página.
3. Te da un enlace tipo `https://algo.netlify.app`. Puedes cambiarle el nombre en *Site settings*.

**Opción B: GitHub Pages (mejor si vas a seguir mejorándola)**
1. Crea una cuenta en github.com y un repositorio nuevo (ej. `mis-finanzas`).
2. *Add file → Upload files* → arrastra todo el contenido de la carpeta → *Commit*.
3. *Settings → Pages → Branch: main / (root) → Save*.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/mis-finanzas/`.

## 3. Instalarla en el iPhone
1. Abre el enlace en **Safari** (tiene que ser Safari).
2. Toca **Compartir** (cuadro con flecha) → **Agregar a pantalla de inicio** → Agregar.
3. Ábrela desde el ícono: se ve a pantalla completa, como una app normal.

## 4. Actualizarla
Edita `index.html` en Windows (VS Code es gratis), sube el archivo de nuevo y en `sw.js`
cambia `misfinanzas-v1` por `misfinanzas-v2`. La próxima vez que abras la app con internet
se actualiza sola. **Tus datos no se borran** al actualizar.

## Cómo funciona
- **Cuentas:** la primera vez, un asistente te pide tus cuentas (Banesco, Mercantil, efectivo, Zelle, Binance…)
  con su saldo actual. Cada cuenta es en Bs o en $. En Inicio ves el **saldo general** en $ y en Bs.
- **Tasa por fecha:** al elegir la fecha de un movimiento, la app busca sola la tasa BCV o paralela de ese día
  (histórico de `ve.dolarapi.com`; respaldo BCV en `api.frankfurter.dev`). Fines de semana y feriados usan la última
  tasa publicada. El histórico se guarda en el teléfono y se actualiza cada 6 horas.
- **Comisiones:** cada cuenta tiene su % de comisión por pago móvil/transferencia (editable). Al registrar un gasto,
  ingreso o transferencia eliges "Sin comisión", el % de la cuenta u "Otro monto". La comisión se descuenta del saldo
  y cuenta como gasto en Necesidades → "🏧 Comisiones bancarias". La app recuerda la última opción por cuenta.
- **Cada gasto o ingreso sale o entra de una cuenta**, y la moneda la define la cuenta.
- **Transferir:** para pasar dinero entre cuentas o comprar dólares (ej. Banesco → Binance). Escribes lo que
  sale y lo que llega, y la app calcula la tasa a la que cambiaste. No cuenta como gasto.
- **¿No cuadra con el banco?** Toca la cuenta, escribe el saldo real y la app lo ajusta.
- **Tasas:** al abrir, busca BCV y paralelo en `ve.dolarapi.com` (API pública de terceros).
  Si falla, toca "Editar a mano". Eliges cuál tasa usar como referencia.
- **Cada movimiento guarda su tasa**, así lo que gastaste en Bs queda valorado en $ al día que lo gastaste.
- **Presupuesto en $:** ingresos del mes − aporte a deudas = monto a repartir 50/30/20 (editable en Ajustes).
  El presupuesto de un mes nuevo se copia del anterior.
- **Alerta de devaluación:** compara lo que valía en $ tu sueldo en Bs el día que cobraste con lo que vale hoy.
- **Ahorro:** metas en $ con abonos y retiros; cuentan para el 20% "Futuro" del mes.

## Importante
- Los datos viven en el almacenamiento de Safari del teléfono. **Exporta un respaldo** (Ajustes → Exportar)
  de vez en cuando y guárdalo en Archivos/iCloud Drive. Si borras la app de la pantalla de inicio, se pierden.
- La app instalada y la página en Safari tienen almacenamientos separados: usa siempre el ícono.
