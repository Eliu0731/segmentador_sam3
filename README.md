# Segmentador SAM 3 para imágenes aéreas

Cuaderno de Google Colab que segmenta imágenes aéreas de cualquier época con SAM 3: pasas un enlace o una ruta, el cuaderno muestra la imagen y dibujas un ejemplo del objeto que quieres encontrar.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Eliu0731/segmentador_sam3/blob/main/Segmentacion_aerea_SAM3.ipynb)

## Qué incluye
- Entrada desde enlace de Drive, URL, ruta o subida; GeoTIFF, JPG, PNG, JP2 y .zip.
- Lienzo interactivo para dibujar ejemplo (+), exclusión (−) y zona de trabajo (ROI).
- Segmentación con SAM 3 (ejemplo y/o texto), por mosaicos para imágenes grandes.
- Instrucciones en lenguaje natural (celda 13b); mejor con `ANTHROPIC_API_KEY` en los secretos de Colab.
- Multiclase, modo AUTO (SAM 2.1/SAM 1 + DINOv2), lote multitemporal y cambio entre fechas.
- Exportación a GeoPackage, GeoJSON, Shapefile, CSV, ráster de etiquetas y PNG.

## Requisitos
- Entorno de ejecución con GPU.
- Acceso aprobado a [facebook/sam3](https://huggingface.co/facebook/sam3) en Hugging Face y un token guardado como secreto `HF_TOKEN`.
