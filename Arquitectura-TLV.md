El programa TLV se articula en tres misiones que comparten una misma arquitectura conceptual de aviónica. Las diferencias principales se plantean como configuraciones de redundancia, cadencias y umbrales.

- **TLV-1: Operetta – _"Un caso de optimismo"_**
  - Objetivo: Probar hardware, software y aerodinámica en vuelo.
  - Financiamiento esperable:
    ```diff
    + ANII;
    + INUMET;
    + FIng.
    ```
  - Motivaciones económicas:
    ```diff
    + Estudio de materiales a velocidad supersónica,
    + patrocinio,
    + teledetección de bajo alcance,
    + aeronomía (análisis atmosférico).
    ```
- **TLV-2: Crescendo – _"Lo justo y necesario"_**
  - Objetivo: Ascender a altura suborbital.
  - Financiamiento esperable:
    ```diff
    + [TLV-1],
    - FIng.
    + FAU.
    ```
  - Motivaciones económicas:
    ```diff
    + [TLV-1],
    + mediciones astrofísicas,
    + física solar,
    + aeronomía profunda,
    + teledetección de medio alcance.
    ```
- **TLV-3: Pentagramma – _"Bernoulli y su Lemniscata"_**
  - Objetivo: Alcanzar órbita estable.
  - Financiamiento esperable:
    ```diff
    + [TLV-2],
    + NASA.
    ```
  - Motivaciones económicas:
    ```diff
    + [TLV-2],
    + facilitar el acceso a órbita y espacio profundo a las agencias internacionales.
    ```

La idea de reutilización es que la lógica general permanezca estable y que las diferencias entre misiones se expresen principalmente mediante configuración de hardware y software.

|Protocolo|Resumen|
|---------|-------|
|**Air Data Computer MIL-STD-810 bus ARINC 429**|Subsistema que garantiza la durabilidad de un producto frente a factores como vibraciones, temperaturas extremas, humedad y caídas.|
|**Flush Air Data System (FADS)**|Sistema de aviónica que calcula parámetros de vuelo críticos (velocidad, altitud, ángulo de ataque y de resbalamiento) utilizando una matriz de sensores (MMRC) de presión instalados al ras del fuselaje, eliminando la necesidad de las tradicionales sondas externas o tubos Pitot.|