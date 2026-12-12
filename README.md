# bank-marketing-eda-cleaning
Data cleaning, exploratory data analysis (EDA), and macroeconomic insights on Portuguese bank term deposit marketing campaigns using Python &amp; Pandas.

# Limpieza de Datos y Análisis Exploratorio: Campañas de Marketing Bancario (Portugal)
Repositorio correspondiente a la pre-entrega de manipulación y limpieza de datos con **Python** y **Pandas**, utilizando el *Bank Marketing Dataset* (`bank-additional-full.csv`, UCI Machine Learning Repository / Kaggle), que registra 41.188 contactos telefónicos de una institución bancaria portuguesa entre mayo de 2008 y noviembre de 2010 junto con indicadores macroeconómicos de la Eurozona.

## Estructura del Repositorio
```text
├── data/
│   ├── raw/          # Dataset original (bank-additional-full.csv)
│   └── processed/    # Dataset limpio listo para análisis (bank_marketing_clean.csv)
├── notebooks/
│   └── 01_data_cleaning_and_eda.ipynb
└── README.md

Diagnóstico y Decisiones de Limpieza
Duplicados e integridad de índice: Se identificaron y eliminaron 12 registros exactamente duplicados (.drop_duplicates()), reseteando el índice con .reset_index(drop=True) para preservar la continuidad estructural (41.176 registros finales).

Nulos camuflados ('unknown'): Si bien el dataset no presentaba valores NaN explícitos, la auditoría sobre variables categóricas detectó valores faltantes codificados como 'unknown':

Imputación por moda (<5% de faltantes): En marital (0.19%), job (0.80%), housing (2.40%), loan (2.40%) y education (4.20%) se reemplazó 'unknown' por np.nan y se imputó con la moda de cada columna para conservar el tamaño muestral sin alterar las distribuciones.

Preservación de categoría en default (20.87%): Dado que más de una quinta parte de los registros carecía de declaración de mora crediticia, se optó por mantener 'unknown' como categoría explícita en lugar de imputar por moda, evitando introducir sesgos optimistas en el perfil de riesgo.

Tratamiento de valor centinela (pdays = 999): El valor 999 indicaba clientes nunca contactados en campañas previas. Para evitar distorsiones en cálculos de promedios, se creó la variable binaria contactado_previamente (0 si no fue contactado antes, 1 en caso contrario) y se reemplazó 999 por np.nan.

Estandarización de tipos de datos: Se mapeó la variable objetivo y ('yes'/'no') a formato numérico binario (1/0) para habilitar el cálculo directo de tasas de conversión, y se convirtieron las variables categóricas al tipo category.

Principales Hallazgos de Negocio
Segmentación ocupacional (job): Los segmentos con mayor tasa de conversión son estudiantes (31.43%) y jubilados (25.26%), que además requieren menor cantidad promedio de llamados, mientras que los trabajadores industriales (blue-collar) concentran un alto volumen de llamadas con la conversión más baja (6.90%).

Efectividad del historial previo (poutcome): Los clientes con conversión exitosa en campañas anteriores vuelven a suscribir en un 65.11% de los casos, frente al 8.83% de los contactos sin historial previo.

Contexto macroeconómico (euribor3m y empleo): Se observa, como si de una paradoja se tratase, un comportamiento contracíclico (ahorro precautorio): durante la etapa de tasas Euríbor altas (>4%) y crecimiento del empleo (+1.12%), la tasa de suscripción fue de apenas 4.84%; tras el estallido de la crisis y el recorte de tasas (<1.5%) con caída del empleo (-2.04%), la conversión subió al 24.02%.

Fatiga comercial (campaign): La tasa de conversión alcanza su máximo en el primer contacto (13.04%) y se sostiene hasta el tercer llamado (11.22%), pero cae abruptamente a 8.49% entre 4 y 6 llamadas y a 4.61% por encima de 6 contactos, evidenciando rendimientos decrecientes y desgaste del cliente.
