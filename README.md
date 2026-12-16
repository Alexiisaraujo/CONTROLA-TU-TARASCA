# SALDO — Finanzas personales y empresariales

## Estructura: todo en la raíz
No hay carpetas. Todos los HTML, CSS, JavaScript y Excel están directamente en la raíz del ZIP para subirlos fácilmente a Git.

## Páginas independientes
- `index.html`: inicio y registro rápido.
- `movements.html`: movimientos.
- `accounts.html`: bolsillos y cuentas.
- `loans.html`: préstamos y cuotas.
- `budgets.html`: presupuestos.
- `reports.html`: informes y gráficos.
- `journal.html`: libro diario.
- `balance.html`: balance general.
- `company.html`: información de empresa.
- `settings.html`: ajustes y temas.

Cada pestaña tiene su propio documento HTML. Los documentos comparten `styles.css`, `config.js`, `core.js` y `reports.js` ubicados en la raíz, para evitar duplicar lógica y mantener los datos y cálculos sincronizados. No hay rutas a carpetas.

## Publicación
Subí todos los archivos manteniendo el mismo nivel (raíz) del repositorio. Abrí `index.html` mediante un servidor estático (GitHub Pages, Vercel o `npx serve .`).

## Datos y sincronización
- Firebase Auth y Firestore dependen de la configuración incluida y de reglas correctas en Firebase Console.
- Si Firebase no está habilitado, se puede usar el modo local de demostración, que no sincroniza entre dispositivos.
- Antes de usar con dinero real, verificá reglas, dominios autorizados y sincronización con dos dispositivos.
- No se almacenan contraseñas en localStorage.

## Contabilidad
El libro diario y el balance general son una base operativa. No reemplazan la validación fiscal/contable brasileña por un contador. El balance depende de que las cuentas y los asientos estén correctamente clasificados.


## Corrección de publicación en Vercel y restauración de sesión
- Se agregó `vercel.json` para indicar que la salida estática es la raíz (`.`) del repositorio.
- Las referencias a CSS/JS usan rutas `./` para ser claras y consistentes.
- Al cambiar de página se muestra una pantalla de carga mientras Firebase restaura la sesión; el login solo aparece después de confirmar que no hay una sesión.
- Si Firebase no está configurado o no carga, se muestra el login con el error correspondiente en lugar de dejar la pantalla de carga.
- Subí todos los archivos de este ZIP a la raíz del repositorio y reemplazá los existentes. En Vercel, confirmá que Root Directory sea `./` y hacé un nuevo deployment.
