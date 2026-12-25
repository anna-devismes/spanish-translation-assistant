# Asistente de traducción al español

Prototipo de traducción del inglés, francés y alemán al español. Usa Qwen2.5-1.5B-Instruct para detectar el idioma, analizar el registro y adaptar el tono de la traducción. La interfaz está hecha con Gradio.

Proyecto final de la [microcredencial Inteligencia Artificial Generativa para Todos de la Universidad Carlos III de Madrid](https://www.uc3m.es/formacion-permanente/Microcredencial-IA-Generativa-Para-Todos).

## Ejecutar en Google Colab

1. Abre [el notebook](asistente_traduccion.ipynb) en Colab con **Archivo → Subir notebook**.
2. En **Entorno de ejecución → Cambiar tipo de entorno de ejecución**, selecciona una GPU T4.
3. Ejecuta las celdas en orden. La primera instala Gradio 6.31.0 y Transformers 5.22.0. El entorno de Colab proporciona PyTorch y la primera carga descarga el modelo de Hugging Face.
4. Abre la interfaz del apartado 6. Selecciona un ejemplo, pulsa **Analizar y traducir** y prueba **Adaptar tono**.

La combinación de versiones fijadas está pendiente de verificar en una sesión nueva de Colab.

## Qué evalué

En el apartado 7 del notebook resumo observaciones del proyecto de clase. El modelo produjo traducciones fluidas que llegaron a cambiar cifras y fechas, invertir quién pedía ayuda o responder a una petición en vez de traducirla.

Esta versión incluye tres entradas nuevas para comprobar si se conservan cantidades, días y quién realiza la acción. Los ejemplos están listos para probarse y todavía no tienen resultados registrados. Revisa la traducción y la adaptación de tono frente al original antes de utilizar el resultado.

## Dependencias y créditos

- [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct), Apache 2.0. El notebook descarga el modelo al ejecutarse.
- [Transformers](https://github.com/huggingface/transformers/blob/main/LICENSE) y [Gradio](https://github.com/gradio-app/gradio/blob/main/LICENSE), Apache 2.0.
- [PyTorch](https://github.com/pytorch/pytorch/blob/main/LICENSE), licencia BSD de tres cláusulas y avisos de terceros.
