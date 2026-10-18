El sistema se organiza alrededor de sensores primarios y un estimador central. La distinción fundamental es entre mediciones y estado estimado.

$$
\text{IMU:}\quad\textbf{a},\omega\quad\text{(medición primaria)}
$$
$$
\text{GNSS:}\quad\textbf{r}_{\mathrm{GNSS}},\textbf{v}_{\mathrm{GNSS}}\quad\text{(medición primaria)}
$$
$$
\text{Magnetómetro:}\quad\textbf{B}\quad\text{(medición primaria)}
$$
$$
\text{Sensores P–T:}\quad P,T\quad\text{(medición primaria)}
$$
$$
\text{EKF:}\quad\hat{\textbf{r}},\hat{\textbf{v}},\nu,\textbf{b}_\textbf{a},\textbf{b}_\textbf{g}\quad\text{(estado estimado)}
$$

La actitud se representa provisionalmente mediante $$\nu$$. La forma concreta de representar la orientación se definirá posteriormente. La IMU proporciona aceleración y velocidad angular a alta frecuencia. La
velocidad y la posición de navegación pueden combinar información inercial
y GNSS.

**Bloque cinematográfico-magnético**

