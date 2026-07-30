# Visor PROA Comunal SPP

Visor de vigilancia de resistencia antimicrobiana de la Red Municipal de
Atención Primaria de San Pedro de la Paz.

- **2025:** año completo, 688 aislamientos.
- **2026:** corte parcial al 30 de junio, 216 aislamientos correspondientes a
  205 pacientes.
- **Comparación interanual principal:** febrero–junio de ambos años, usando
  todos los aislamientos.
- **Análisis clínico 2026:** primer aislamiento por paciente.

## Abrir el visor

GitHub Pages publica `index.html` desde la raíz de la rama `main`. El archivo es
autónomo y no requiere una base de datos ni un servidor de aplicación.

## Reglas metodológicas

La resistencia se calcula como:

`R / (S + I + R)`

El denominador incluye únicamente resultados informados para cada
antimicrobiano. Los resultados intermedios se mantienen separados.

La comparación interanual comienza en febrero porque enero de 2026 tiene
cobertura parcial. En 2025 no existe identificador de paciente,
por lo que ese año no permite seleccionar el primer aislamiento ni estimar
pacientes únicos. Las comparaciones de cefalosporinas de primera y tercera
generación se identifican como *proxy de clase* cuando cambia la molécula
marcadora entre las fuentes.

La carga por población se presenta solo para 2026, utilizando el padrón per
cápita 2026. Debe interpretarse como **carga observada por población inscrita**,
no como incidencia.

## Privacidad

El visor publicado contiene exclusivamente datos agregados. Este repositorio
público fue creado desde cero y no contiene el historial de la versión privada.
No publica el Excel original ni registros microbiológicos fila a fila, RUT,
nombres, fechas de nacimiento, fechas individuales de atención o
identificadores de solicitudes.

Los resultados territoriales utilizan la denominación acordada:

**CESFAM Boca Sur (Incluye CECOSF Michaihue y CECOSF Boca Sur Viejo)**

## Estructura

- `index.html`: visor autónomo publicado por GitHub Pages.
- `.nojekyll`: evita que GitHub Pages transforme el visor durante la
  publicación.
- `README.md`: documentación metodológica y de privacidad.

## Actualización

La actualización se prepara y valida fuera de este repositorio. Después se
reemplaza `index.html` por un nuevo snapshot agregado.

La base clínica original debe permanecer fuera de este repositorio público.
