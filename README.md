# Surebets en fútbol: predicción del cambio del margen de arbitraje

Proyecto de aprendizaje profundo. Se usan las cuotas 1X2 de cuatro casas de apuestas (Pinnacle, Singbet, SBOBET y Bet365) para ver si una red neuronal puede anticipar el cambio del margen de arbitraje entre 6 horas antes del partido (T3) y el cierre del mercado.

## Contenido

```
surebets-futbol/
├── notebooks/
│   └── surebets.ipynb      # código completo (partes 1, 2 y 3)
├── informe/
│   └── informe_surebets_mejorado.docx
├── data/                   # aquí va fotos.csv (no se sube)
├── requirements.txt
└── README.md
```

El notebook tiene tres partes:

1. **Preparación de datos:** limpieza, cuotas a probabilidades, variables, partición por fechas, estandarización y líneas base (predecir 0 y regresión Ridge).
2. **Red neuronal:** PyTorch con embedding de la liga, pérdida de Huber ponderada y parada temprana. Incluye evaluación con alertas, top-k y ablaciones.
3. **Simulación de latencia:** cuántas surebets nuevas se alcanzarían a aprovechar según el tiempo de reacción.

## Datos

El archivo `fotos.csv` (63.597 partidos, 55 columnas) no está en el repositorio. Para correr el notebook:

- **En Colab:** ejecutar la celda de subida (solo la primera vez) y el archivo queda en `MyDrive/surebets/fotos.csv`.
- **Local:** poner el archivo en `data/fotos.csv`.

## Cómo correrlo

```bash
pip install -r requirements.txt
jupyter notebook notebooks/surebets.ipynb
```

La celda de subida del inicio solo sirve en Colab, en local se puede omitir.

## Resultados principales

Partición por fechas: entrenamiento 2018-2023, validación 2024 y prueba 2025-2026.

| Modelo | MAE prueba |
| --- | --- |
| Base 0 (ΔM = 0) | 0,00641 |
| Regresión Ridge | 0,00576 |
| Red neuronal (w = 1) | 0,00559 |

La red mejora un poco el error, pero para detectar las surebets nuevas no supera a una regla simple basada en el margen en T3 (solo hay 27 casos en prueba). En la simulación de latencia, las surebets nuevas duran una mediana de 2 minutos. Los detalles y las limitaciones están en el informe.
