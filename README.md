# Segmentador SAM 3 para imágenes aéreas

Cuaderno de Google Colab que segmenta imágenes aéreas de cualquier época con SAM 3: pasas un enlace o una ruta, el cuaderno muestra la imagen y dibujas un ejemplo del objeto que quieres encontrar.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Eliu0731/segmentador_sam3/blob/main/Segmentacion_aerea_SAM3.ipynb)

## Qué incluye
- Entrada desde enlace de Drive, URL, ruta o subida; GeoTIFF, JPG, PNG, JP2 y .zip.
- Panel interactivo (Leaflet) con mapa base OSM / satélite Esri cuando la imagen está georreferenciada, y sin mapa base cuando no lo está.
- Dibujo de ejemplo (+), exclusión (−) y zona de trabajo (ROI) directamente sobre el panel.
- Vista en vivo de la segmentación: mosaico actual y polígonos a medida que aparecen, con barra de progreso.
- Segmentación con SAM 3 (ejemplo y/o texto), por mosaicos para imágenes grandes.
- Instrucciones en lenguaje natural (celda 13b) con el modelo que elijas: Claude, Gemini, DeepSeek, Qwen, OpenRouter, OpenAI u otro servicio compatible con OpenAI. Guarda la clave en los secretos de Colab (`ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `DEEPSEEK_API_KEY`, `DASHSCOPE_API_KEY`, `OPENROUTER_API_KEY`, `OPENAI_API_KEY` u `OTRO_API_KEY`). Sin clave usa un intérprete local limitado.
- Multiclase, modo AUTO (SAM 2.1/SAM 1 + DINOv2), lote multitemporal y cambio entre fechas.
- Exportación a GeoPackage, GeoJSON, Shapefile, CSV, ráster de etiquetas y PNG.

## Requisitos
- Entorno de ejecución con GPU.
- Acceso aprobado a [facebook/sam3](https://huggingface.co/facebook/sam3) en Hugging Face y un token guardado como secreto `HF_TOKEN`.
