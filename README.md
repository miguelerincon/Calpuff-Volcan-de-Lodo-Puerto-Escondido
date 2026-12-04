# Modelación de la Dispersión Atmosférica de Gases Asociados a un Sistema Diapírico de Lodo mediante CALPUFF

**Caso de estudio:** Puerto Escondido, Córdoba, Colombia.

## 1. Descripción del proyecto

Este proyecto desarrolla un flujo de trabajo de modelación de la dispersión atmosférica para estudiar el comportamiento de los gases asociados a un sistema diapírico de lodo localizado en Puerto Escondido, Córdoba, Colombia.

La modelación contempla tres contaminantes:

- Metano (CH₄).
- Dióxido de carbono (CO₂).
- Sulfuro de hidrógeno (H₂S).

El flujo de trabajo integra el procesamiento de información topográfica, la preparación de datos de uso del suelo, la modelación meteorológica, la simulación de la dispersión atmosférica y el procesamiento de los campos de concentración.

## 2. Flujo de trabajo de modelación

El proyecto está organizado en seis etapas:

| Etapa | Directorio | Función principal |
|---|---|---|
| 1 | TERREL | Procesamiento de información del terreno (topografía). |
| 2 | CTGPROC | Procesamiento de información de uso y cobertura del suelo. |
| 3 | MAKEGEO | Preparación de información geográfica y geofísica. |
| 4 | CALMET | Modelación meteorológica diagnóstica. |
| 5 | CALPUFF | Simulación de la dispersión atmosférica. |
| 6 | CALPOST | Procesamiento y análisis de los resultados de concentración. |

## 3. Escenarios de emisión

Se consideran tres escenarios de emisión, representados mediante archivos de entrada independientes:

- **E1 – Optimista:** escenario de menores emisiones.
- **E2 – Base:** escenario de referencia.
- **E3 – Pesimista:** escenario de mayores emisiones.

Los archivos correspondientes se encuentran en el directorio `CALPUFF`.

## 4. Estructura del repositorio

```text
Modelacion_Dispersion_Atmosferica_Puerto_Escondido/
├── TERREL/
├── CTGPROC/
├── MAKEGEO/
├── CALMET/
├── CALPUFF/
├── CALPOST/
├── .gitignore
└── README.md
```

Cada directorio contiene los archivos de configuración, datos de entrada, ejecutables y resultados seleccionados correspondientes a su respectiva etapa.

## 5. Herramientas de modelación

El flujo de trabajo utiliza los siguientes componentes del sistema CALPUFF:

- **TERREL:** procesamiento de datos topográficos.
- **CTGPROC:** procesamiento de información de uso del suelo.
- **MAKEGEO:** generación de información geofísica para el dominio de modelación.
- **CALMET:** generación de campos meteorológicos tridimensionales.
- **CALPUFF:** simulación de la dispersión atmosférica.
- **CALPOST:** procesamiento de concentraciones y generación de productos para el análisis espacial y temporal.

## 6. Datos y reproducibilidad

El repositorio reúne una selección de ejecutables, archivos de configuración, datos de entrada y resultados de las diferentes etapas del proceso de modelación.

Debido a las restricciones de tamaño de archivos de GitHub, algunos archivos meteorológicos y ejecutables de gran tamaño no se incluyen directamente en el control de versiones. Estos deberán obtenerse por separado para reproducir completamente el flujo de trabajo.

Se utilizan enlaces simbólicos para referenciar archivos compartidos entre las etapas de modelación, evitando duplicaciones innecesarias de información.

## 7. Alcance científico

El proyecto busca caracterizar los patrones espaciales y temporales de dispersión atmosférica de CH₄, CO₂ y H₂S asociados a un sistema diapírico de lodo.

Los resultados de la modelación permiten examinar la distribución de las concentraciones en el dominio de estudio y constituyen una herramienta de apoyo para el análisis ambiental, la interpretación de los procesos de dispersión y la evaluación de posibles áreas de influencia.

## 8. Localización del área de estudio

**Puerto Escondido, departamento de Córdoba, Colombia.**

---

**Proyecto de investigación en modelación atmosférica.**
