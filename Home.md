# Reporte Práctica IIoT: Control de Nivel de Tanque Químico

## 1. Diseño y Lógica Combinacional
El sistema controla el nivel de un tanque mediante 3 sensores de entrada (B1, B2, B3) y 5 luces indicadoras (H1 a H5). El llenado ocurre estrictamente de abajo hacia arriba:
* **H1 (Nivel Correcto):** B1 y B2 activos, B3 inactivo.
* **H2 (Nivel Bajo):** Solo B1 activo.
* **H3 (Nivel Alto / Desbordamiento):** B1, B2 y B3 activos simultáneamente.
* **H4 (Tanque Vacío):** Ningún sensor (B1, B2, B3) activo.
* **H5 (Error):** Falla de coherencia física en los sensores (ej. un sensor superior detecta líquido mientras que el inferior no).

## 2. Diagramas Ladder (Software)
La lógica fue diseñada e implementada usando contactos y bobinas booleanas tanto en CODESYS como en OpenPLC. 

*(Pega aquí los enlaces de las imágenes de tus diagramas Ladder y HMI)*

## 3. Hardware y Limitaciones de Implementación
Para la validación de hardware, se estructuró la conexión de entradas (pulsadores) y salidas (indicadores LED). Sin embargo, debido a la indisponibilidad de componentes físicos en el momento de la práctica (PLC/Microcontrolador), la validación de Entradas/Salidas se realizó íntegramente a través de la interfaz de monitoreo en tiempo real y simulación de CODESYS y OpenPLC. Esta simulación demuestra el dominio del entorno y el correcto funcionamiento de la lógica exigida en el enunciado.

## 4. Pruebas y Video de Demostración
La validación se ejecutó exitosamente, comprobando las secuencias normales de llenado, el estado de vacío y el disparo de la alarma de error.

**Enlace al video de demostración:** *(Pega aquí el link de tu video de YouTube o Teams)*
