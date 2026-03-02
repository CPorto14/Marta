# Marta
Desarrollo programa similitudes

import pandas as pd

import re
from fuzzywuzzy import fuzz

def limpiar_texto(texto):

    if pd.isna(texto):
        return ""
    texto = str(texto).lower().strip()
    texto = re.sub(r'\s+', ' ', texto)
    return texto

def calcular_similitud(marca1, marca2):
    return fuzz.ratio(marca1, marca2)

archivo_excel = 'GACETAS_2026.xlsx'  


hoja_principal = 'cliente' 
hoja_secundaria = 'terceros'  


try:

    df_principal = pd.read_excel(archivo_excel, sheet_name=hoja_principal)
    df_secundaria = pd.read_excel(archivo_excel, sheet_name=hoja_secundaria)
except FileNotFoundError:
    print(f"Error: No se encontró el archivo '{archivo_excel}'. Asegúrate de que esté en el directorio actual.")
    exit()
except Exception as e:
    print(f"Error al leer el archivo Excel: {e}")
    exit()


if 'MARCA' not in df_principal.columns:
    print("Error: La columna 'MARCA' no existe en la hoja principal.")
    exit()
if 'MARCA' not in df_secundaria.columns:
    print("Error: La columna 'MARCA' no existe en la hoja secundaria.")
    exit()


marcas_principal = df_principal['MARCA'].apply(limpiar_texto).tolist()
marcas_secundaria = df_secundaria['MARCA'].apply(limpiar_texto).tolist()

resultados = []


for i, marca1 in enumerate(marcas_principal):
    for j, marca2 in enumerate(marcas_secundaria):
        similitud = calcular_similitud(marca1, marca2)
        if similitud > 75: 
            resultados.append({
                'Hoja_Cliente ': df_principal['MARCA'].iloc[i], 
                'Hoja_Terceros': df_secundaria['MARCA'].iloc[j],
                'Similitud_Porcentaje': similitud
            })


df_resultados = pd.DataFrame(resultados)

# Exportar a un nuevo archivo Excel
archivo_salida = 'resultados_similitud.xlsx'
df_resultados.to_excel(archivo_salida, index=False)

print(f"Proceso completado. Los resultados se guardaron en '{archivo_salida}'.")
print(f"Total de comparaciones con similitud >75%: {len(resultados)}") 
