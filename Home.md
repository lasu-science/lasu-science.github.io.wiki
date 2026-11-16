Bienvenido a la documentación oficial de la Unión Científica Latinoamericana (LASU).

Este espacio reúne la documentación de LASU, proporcionando una base de conocimiento organizada para el desarrollo de proyectos, la investigación, la ingeniería y las operaciones de la organización.

Aquí se establecen los fundamentos, procedimientos, especificaciones y criterios que orientan nuestras actividades, con el propósito de mantener la coherencia técnica, la trazabilidad de las decisiones y la continuidad del conocimiento a lo largo del tiempo.

La documentación constituye una referencia de trabajo para los integrantes y colaboradores de LASU, y un medio para registrar los avances, las metodologías y los resultados obtenidos durante el desarrollo de nuestras iniciativas.

Nuestro compromiso es promover una práctica científica rigurosa, una ingeniería fundamentada y una cultura de documentación que permita construir sobre el conocimiento existente.

### Ficha técnica confirmada de TLV-1

|A1 (nombre de característica)|B1 (valor de capa, milímetros)|C1 (descripción)|D1 (observaciones)|
|-----------------------------|------------------------------|----------------|---------------------|
|```R_ext```|$\sum G+R_C$|Radio total||
|```R_C```|$80$|Radio de la cámara de combustión|Sistema abierto|
|```G_grano```|$31$|Grosor del grano|Compuesto de Perclorato de Amonio (APCP)|
|```G_liner```|$1$|Grosor del liner|`(DGEBA+Thiokol LP-3);hardener isoforondiamina: (1:1):0,5 (% p/p)`|
|```G_aislante```|$8$|Grosor del aislante|Caucho Etileno-Propileno-Dieno-Monómero (EPDM)|
|```G_carcasa```|$4$|Grosor de la carcasa interna|Acero 4130 Cromo-Molibdeno (0,3% Carbono)|
|```G_anular```|$27$|Grosor auxiliar para electrónica||
|```G_fuselaje```|$4$|Grosor del fuselaje externo|Aluminio|
|```L_total```|$\sum H$|Longitud total||
|```L_nariz```|$600$|Longitud de la nariz cónica||
|```L_control```|$400$|Longitud de la bahía de aviónica||
|```L_recuperacion```|$500$|Longitud de la sección de paracaídas y rejillas de frenado||
|```L_motor```|$3500$|Longitud de la sección de motor||
|```L_tobera```|$500$|Longitud de la sección de tobera||

|A2 (nombre de característica)|B2 (valor de ángulo, grados*)|C2 (descripción)|D2 (especificaciones)|
|-----------------------------|-----------------------------|----------------|---------------------|
|```A_conv```|$22.5$|Ángulo de la sección convergente de la tobera||
|```A_div```|$2A_\text{conv}$|Ángulo de la sección divergente de la tobera||

|Identificador|Requisito|Descripción|
|-------------|---------|-----------|
|```REQ-1```|Vuelo estable|$\textrm{AoA}$<sub>max</sub>$\le2°,\quad\omega$<sub>roll</sub>$\le\frac{1}{3}\frac{\text{rad}}{\text{s}}$|
|```REQ-2```|Aterrizaje preciso|$\text{error}\lt50\text{ m}$|
|```REQ-3```|Telemetría y conectividad|Conexión ininterrumpida, estable e instantánea|
|```REQ-4```|Integridad estructural|$\text{Factor de Seguridad}\ge1.6$|

> *Aclaración sobre el sistema referencial del inciso de la columna B2: **Respecto a las paralelas del eje longitudinal secantes con el primer punto desde la sección posterior a la anterior.**

### Secuencia de ignición

Primer igniter (filamento $\text{NiCr}$)<br>Segundo igniter (cápsula detonante $\text{BKNO}_3$)

### Análisis Físico–Matemático preliminar

La velocidad de escape de los gases de combustión es aproximable mediante la expresión que se muestra a continuación.

$$
v_e=\sqrt{\frac{2\gamma RT_c}{\gamma-1}\left(1-\left(\frac{p_e}{p_c}\right)^\frac{\gamma}{\gamma-1}\right)}
$$

Asimismo, se cumplen:

$$
\dot{m}=\frac{Ap_t}{\sqrt{T_t}}\cdot\sqrt{\frac{\gamma M}{R}}\cdot\text{Ma}\left(1+\frac{\gamma-1}{2}\text{Ma}^2\right)^{-\frac{\gamma+1}{2(\gamma-1}}
$$

$$
\frac{A}{A^{*}}=\frac{1}{\text{Ma}}\left[\frac{2}{\gamma+1}\left(1+\frac{\gamma-1}{2}\text{Ma}^2\right)\right]^{\frac{\gamma+1}{2(\gamma-1)}}
$$

Ambas obtenidas de las ecuaciones de flujo compresible cuasiunidimensional e isentrópico.

## Proyectos

|Nombre|Estado|Ejecución|
|----|-|-|
|Helium-3|![model1](https://img.shields.io/badge/Planificando-yellow)|En serie|
|Solaris|![model1](https://img.shields.io/badge/Planificando-yellow)|En serie|
|Φ-CRISPR-Cas9*|![model1](https://img.shields.io/badge/Atrasado-orange)|En paralelo|

*El laboratorio Φ-CRISPR-Cas9 requiere equipamiento especializado para desarrollar investigaciones en biotecnología, biología molecular y caracterización fisicoquímica de materiales. Los sistemas de extracción con filtración HEPA, regulación de temperatura y humedad, almacenamiento de vidrio borosilicato y criogenia permitirán establecer condiciones ambientales y de conservación adecuadas, mientras que la cámara de vacío, el destilador y el baño de ultrasonido facilitarán distintos procesos de preparación, acondicionamiento y tratamiento de muestras.

La instrumentación analítica, compuesta por conductímetro, refractómetro, hidrómetro, centrífuga de mesa, espectrómetro de masas y microscopio electrónico, permitirá medir propiedades fisicoquímicas, separar componentes y caracterizar muestras con distintos niveles de precisión y resolución. Por su parte, el mecanismo de hidrometalurgia estará destinado a procesos específicos de separación y recuperación de materiales, siempre que estos formen parte de las líneas experimentales del proyecto.

La incorporación de estos recursos busca fortalecer la autonomía técnica del laboratorio, mejorar la reproducibilidad de los experimentos y ampliar sus capacidades de análisis e investigación. La selección y adquisición se realizarán progresivamente, priorizando las necesidades científicas, la seguridad, los costes operativos y la posibilidad de establecer colaboraciones con instituciones que dispongan de equipamiento avanzado.