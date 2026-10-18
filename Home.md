Bienvenido a la documentación oficial de la Unión Científica Latinoamericana (LASU).

Este espacio reúne la documentación de LASU, proporcionando una base de conocimiento organizada para el desarrollo de proyectos, la investigación, la ingeniería y las operaciones de la organización.

Aquí se establecen los fundamentos, procedimientos, especificaciones y criterios que orientan nuestras actividades, con el propósito de mantener la coherencia técnica, la trazabilidad de las decisiones y la continuidad del conocimiento a lo largo del tiempo.

La documentación constituye una referencia de trabajo para los integrantes y colaboradores de LASU, y un medio para registrar los avances, las metodologías y los resultados obtenidos durante el desarrollo de nuestras iniciativas.

Nuestro compromiso es promover una práctica científica rigurosa, una ingeniería fundamentada y una cultura de documentación que permita construir sobre el conocimiento existente.

### Ficha técnica confirmada de TLV-1

|A (nombre de característica)|B (valor de capa, milímetros)|C (descripción)|
|----------------------------|-----------------------------|---------------|
|```R_ext```|$169$|Radio exterior del fuselaje|
|```R_grano_int```|$80$|Radio interno del grano|
|```R_grano_ext```|$113$|Radio externo del grano|
|```G_liner```|$4$|Grosor del liner (Epoxi)|
|```G_aislante```|$8$|Grosor del aislante (EPDM)|
|```G_carcasa```|$7$|Grosor de la carcasa (acero 4130)|
|```G_anular```|$29$|Volumen auxiliar para electrónica|
|```G_fuselaje```|$4$|Grosor del fuselaje (aluminio)|
|```H_total```|$5000$|Altura total|
|```H_nariz```|$600$|Altura de la nariz cónica|
|```H_control```|$400$|Altura de la bahía de aviónica|
|```H_motor```|$3500$|Altura de la sección de motor|
|```H_recuperacion```|$500$|Altura de la sección de paracaídas y rejillas de frenado|
|```H_tobera```|$500$|Altura de la sección de tobera|

|Requisito|Descripción|
|---------|-----------|
|```REQ-1```: Vuelo estable|$\textrm{AoA}$<sub>max</sub>$\le2°,\quad\omega$<sub>roll</sub>$\le\frac{1}{100}\frac{\text{rad}}{\text{s}}$|
|```REQ-2```: Aterrizaje preciso|$\text{error}\lt50\text{ m}$|
|```REQ-3```: Telemetría y conectividad|Conexión ininterrumpida, estable e instantánea|
|```REQ-4```: Integridad estructural|$\text{FdS}\ge1.6$|

Secuencia de ignición:
1. Descarga por arco eléctrico (AFCC)
2. Primer igniter (filamento $\text{NiCr}$)
3. Segundo igniter (cápsula detonante $\text{BKNO}_3$)
4. Ignición principal

La velocidad de escape es aproximable mediante la expresión que se muestra a continuación.

$$
v_e=\sqrt{2\Gamma RT_c\left(1-\left(\frac{p_e}{p_c}\right)^{\Gamma^{-1}}\right)},\quad\Gamma=\frac{\gamma}{\gamma-1}
$$

**Sistema de Redundancia por Fusión Matricial (MMRS: _Matrix Marging Redundancy System_)**

Pipeline de diseño
1. FreeCAD (geometría)
2. CfdOF (dominio, malla, solver)
3. ```rhoCentralFoam``` (ajuste paramétrico en régimen supersónico)
4. ParaView

Diseño FADS

5. Inducción de presiones en inlets
6. Tabla CFD (Mach, $\alpha$, $\beta$) → (P1...P7)
7. Regresión → coeficientes Final Prediction Error (FPE)
8. MMRC (calibrado)

### Proyectos

|Nombre|Estado|Ejecución|
|----|-|-|
|Helium-3|![model1](https://img.shields.io/badge/Planificando-yellow)|En serie|
|Solaris|![model1](https://img.shields.io/badge/Planificando-yellow)|En serie|
|Φ-CRISPR-Cas9*|![model1](https://img.shields.io/badge/Atrasado-orange)|En paralelo|

### *Laboratorio

1. Extractor (filtro HEPA)
2. Cámara de vacío
3. Termostato + higrostato
4. Conductímetro, refractómetro, hidrómetro
5. Almacenamiento de vidrio borosilicato para reactivos
6. Mecanismo de hidrometalurgia
7. Centrífuga de mesa
8. Destilador
9. Espectrómetro de masas
10. Baño de Ultrasonido de Alta Frecuencia (UHFB)
11. Microscopio electrónico
12. Mecanismo de criogenia