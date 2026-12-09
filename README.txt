Steward v2
Actualiza los archivos del repositorio GitHub Pages reemplazando los anteriores.
IMPORTANTE: los datos existentes se conservan en localStorage bajo la clave steward-v1. La nueva versión lee el mismo formato y añade closedMonths sin borrar ingresos ni personas.
Funciones nuevas: navegación fija sin desplazamiento, diezmo destacado, selector de periodos, cierre/archivo mensual, consulta de meses cerrados y protección contra edición de meses cerrados.
Al subir los archivos, el service worker steward-v2-cache fuerza la descarga de la versión nueva. Abre la aplicación con internet una vez y espera a que actualice; no borres los datos del sitio ni el almacenamiento del navegador.
Exporta un respaldo antes de actualizar por precaución.
