# Notas de Desarrollo

## Procesamiento de Datos Previo
- El archivo original venía en codificación `Latin-1` y con separador de tuberías `|`.
- Se unificó a `UTF-8` y separador `,` usando el comando:
  `iconv -f ISO-8859-1 -t UTF-8 origen.csv | sed 's/|/,/g' > destino.csv`

## Errores Encontrados y Soluciones
### Error de Timeout en PyGWalker
- **Problema:** Los gráficos daban error de *timeout* por volumen de datos.
- **Solución:** Se activó el motor DuckDB agregando el parámetro `kernel_computation=True` en la función `pyg.walk()`.

## Pendientes / Próximos Pasos
- Optimizar los tipos de datos de las columnas para consumir menos memoria RAM.
- Agregar gráficos de tendencias temporales.