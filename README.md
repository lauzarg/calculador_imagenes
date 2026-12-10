# Calculador de Elementos en Planos/Documentos

Aplicación desarrollada con Streamlit para medir elementos en imágenes o PDFs. Permite cargar un documento, definir sus dimensiones reales, dibujar un rectángulo sobre el elemento a medir y guardar las mediciones con nombre, etiquetas y cuadrante para su análisis posterior.

## Contenido del repositorio

- `app.py` — aplicación principal en Streamlit.
- `requirements.txt` — dependencias del proyecto.
- `README.md` — documentación del proyecto.

## Funcionalidades

- Carga de imágenes y PDFs.
- Definición manual de ancho y alto reales del documento.
- Dibujo de un rectángulo sobre el elemento a medir.
- Cálculo de:
  - ancho real
  - alto real
  - área real
  - porcentaje respecto al ancho total
  - porcentaje respecto al alto total
  - porcentaje de área respecto al documento
- Detección del cuadrante del elemento en la página.
- Registro del elemento y de la actividad que realiza.
- Clasificación mediante categorías para representación, función, iconicidad, funcionalidad, relación con texto, etiqueta verbal, contenido científico, estereotipos, plano y actividad/composición.
- Guardado de mediciones en memoria.
- Visualización de todas las mediciones realizadas.
- Descarga de una planilla Excel organizada en columnas como la matriz de análisis, con superficie en cm² y porcentaje de página.
- Botón para limpiar la selección del rectángulo.

## Requisitos

- Windows, macOS o Linux
- Python 3.11 (recomendado)
- `git`

## Instalación (Windows - PowerShell)

1. Clona el repositorio:

```powershell
git clone https://github.com/lauzarg/calculador_imagenes.git
cd calculador_imagenes
```

2. Crea y activa un entorno virtual con Python 3.11:

```powershell
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
```

Si tu sistema no tiene `py -3.11`, instala Python 3.11 desde https://www.python.org/

3. Actualiza `pip` e instala las dependencias:

```powershell
python -m pip install --upgrade pip wheel setuptools
pip install -r requirements.txt
```

4. Ejecuta la aplicación:

```powershell
python -m streamlit run app.py
```

Abre la URL que Streamlit muestra, normalmente:

```text
http://localhost:8501
```

## Instalación con Conda

```bash
conda create -n calcimg python=3.11 -y
conda activate calcimg
pip install -r requirements.txt
python -m streamlit run app.py
```

## Uso

1. Sube una imagen o un PDF desde la barra lateral.
2. Define la unidad de medida y las dimensiones reales del documento.
3. Ajusta el ancho de visualización si lo deseas.
4. Dibuja un rectángulo sobre el elemento a medir.
5. Ingresa el elemento, el número de página y la actividad que realiza.
6. Selecciona las categorías que correspondan en la sección `Clasificación`.
7. Revisa el cuadrante detectado y las medidas calculadas.
8. Presiona `Guardar medición` para registrar el elemento.
9. Descarga la planilla Excel con las categorías distribuidas en columnas.

## Archivos importantes

- `app.py` — lógica principal y UI.
- `requirements.txt` — dependencias del proyecto.

## Dependencias principales

- `streamlit`
- `streamlit-drawable-canvas`
- `numpy<2`
- `pandas`
- `pymupdf`
- `pillow`
- `openpyxl`

## Licencia

Este proyecto se publica bajo la **Licencia MIT** con los titulares de copyright:

- `lauzarg`
- `GitHub Copilot`

Resumen de la licencia MIT:

- Tipo: licencia permisiva y de código abierto.
- Permisos: permite usar, copiar, modificar, fusionar, publicar, distribuir, sublicenciar y vender el software.
- Requisito principal: conservar el aviso de copyright y el texto de la licencia en todas las copias o partes sustanciales.
- Limitación de responsabilidad: el software se entrega “tal cual”, sin garantías; los autores no son responsables por daños.
- Compatibilidad: puede incorporarse en proyectos propietarios (no obliga a abrir el código derivado).

