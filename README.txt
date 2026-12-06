# Steward

Aplicación personal para registrar ingresos y apartar automáticamente el 10% como diezmo.

## Incluye
- Registro de ingresos en USD, fecha, persona y nota.
- Cálculo automático del diezmo (10%) y saldo disponible (90%).
- Lista de personas y totales por persona.
- Historial mensual.
- Exportación e importación de respaldo JSON.
- Almacenamiento local del navegador y caché offline (PWA).

## Importante sobre el uso offline
Los datos se guardan localmente en el navegador del dispositivo. No hay cuenta ni sincronización en la nube. Exporta respaldos con frecuencia. Si borras los datos del navegador o desinstalas/limpias la aplicación, podrías perder los registros.

Para instalarla como PWA en Android, primero publica esta carpeta en un sitio HTTPS (por ejemplo, GitHub Pages) y abre el enlace en Chrome; luego usa el menú de Chrome > "Instalar aplicación" o "Añadir a pantalla de inicio". Después de la primera carga, el shell de la app queda disponible offline. La primera instalación requiere conexión.

También puedes abrir `index.html` directamente para probar la app, pero el modo instalable/offline completo depende de servirla desde HTTPS para que funcione el service worker.

## Fórmula
Para cada ingreso: diezmo = cantidad × 0.10. Disponible = cantidad − diezmo. Los valores se calculan por ingreso y se redondean a centavos.
