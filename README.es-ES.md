

# **ConflictBank** 🏦
## 🎉 Descripción General

Bienvenido a **ConflictBank 🏦**, el primer benchmark integral para analizar el comportamiento de los modelos simulando conflictos de conocimiento encontrados durante las etapas de pre-entrenamiento e inferencia. Este benchmark incluye **7,453,853** pares de afirmación-evidencia y **553,117** pares de pregunta-respuesta, cubriendo tres causas principales de conflicto: conflicto de desinformación, conflicto temporal y conflicto semántico.

Este repositorio incluye scripts para descargar los conjuntos de datos de ConflictBank, así como scripts para evaluar y entrenar modelos en ConflictBank 🏦.

## ⚙️ **Instalación

Clona este repositorio e instala los paquetes requeridos:

```bash
git clone https://github.com/zhaochen0110/conflictbank.git
cd conflictbank
pip install -r requirements.txt
```

## **📊 Inicio Rápido

### **🚧 Carga de Datos

Puedes obtener ConflictBank mediante el siguiente código:

```python
from datasets import load_dataset
# load the claim-evidence pairs
dataset = load_dataset("Warrieryes/CB_claim_evidence")
# load the QA pairs
dataset = load_dataset("Warrieryes/CB_qa")
```

### **💎 Evaluación a Gran Escala

Para replicar los resultados experimentales de nuestro artículo, ejecuta:

```bash
python inference.py --model_path "$model_path" \
--input_dir "$input_dir" \
--out_dir "$out_dir" 

python evaluate.py "$input_dir/$model_name" "$out_dir" 
```

### 🚅 Pre-entrenamiento Continuo

Para un análisis adicional, hemos liberado todos los LLM con conflictos integrados utilizados en nuestro análisis experimental.

También puedes entrenar tu propio modelo utilizando [llama_factory](https://github.com/hiyouga/LLaMA-Factory) con el siguiente script de entrenamiento:

```bash
python src/train_bash.py \
--stage pt \
--model_name_or_path $MODEL_PATH \
--do_train \
--dataset $DATA_PATH \
--overwrite_cache \
--finetuning_type full \
--output_dir $OUTPUT_PATH \
--per_device_train_batch_size 32 \
--gradient_accumulation_steps 1 \
--lr_scheduler_type cosine \
--use_fast_tokenizer \
--logging_steps 1 \
--max_steps 4500 \
--learning_rate 2e-5 \
--fsdp "shard_grad_op auto_wrap" \
--fsdp_transformer_layer_cls_to_wrap 'LlamaDecoderLayer' \
--save_steps 10000 \
--flash_attn \
--save_safetensors False \
--plot_loss \
--report_to wandb \
--overwrite_output_dir \
--cache_path $TOKENIZER_PATH \
--max_length 4096 \
--bf16
```

## **🏗️ Construcción de Conjuntos de Datos

También proporcionamos un pipeline detallado para generar nuestro conjunto de datos desde cero.

### Paso 1: Descargar y Configurar Wikidata

Primero, necesitarás instalar SLING, un framework para la semántica de frames del lenguaje natural, y obtener los conjuntos de datos relevantes:

```bash
# Install SLING via pip.
pip3 install https://ringgaard.com/data/dist/sling-3.0.0-py3-none-linux_x86_64.whl

# Download SLING KB and en wikidata mapping.
sling fetch --dataset kb,mapping --overwrite
```

### Paso 2: Extracción de Hechos y Construcción de Afirmaciones en Conflicto

A continuación, utiliza el script proporcionado para extraer hechos y construir afirmaciones en conflicto:

```bash
python3 data_construct.py \
    --qid_names_file "$QID_NAMES_FILE" \
    --kb_file "$KB_FILE" \
    --fact_triples_file "$FACT_TRIPLES_FILE" \
    --templates_file "$TEMPLATES_FILE" \
    --conflict_row_output_file "$CONFLICT_ROW_OUTPUT_FILE" \
    --relation_to_object_output_file "$RELATION_TO_OBJECT_OUTPUT_FILE" \
    --s_r_object_output_file "$S_R_OBJECT_OUTPUT_FILE" \
    --fact_conflict_output_file "$FACT_CONFLICT_OUTPUT_FILE"

```

### Paso 3: Generar Evidencia de Conflicto

Genera evidencia para los conflictos utilizando un modelo pre-entrenado. Especifica el tipo de conflicto que deseas simular:

```bash
CONFLICT_TYPE="semantic_conflict" # Options: 'correct', 'fact_conflict', 'temporal_conflict', 'semantic_conflict'

python3 generate_conflicts.py \
    --model_name "$MODEL_NAME" \
    --file_path "$FILE_PATH" \
    --output_dir "$OUTPUT_DIR" \
    --num_batch "$NUM_BATCH" \
    --conflict_type "$CONFLICT_TYPE"

```

### Paso 4: Control de Calidad

Finalmente, ejecuta el script de control de calidad para garantizar la integridad y calidad del conjunto de datos:

Utilizamos el modelo [**deberta-v3-base-tasksource-nli**](https://huggingface.co/sileod/deberta-v3-base-tasksource-nli) para tareas de NLI y el modelo [**all-mpnet-base-v2**](https://huggingface.co/sentence-transformers/all-mpnet-base-v2) para embeddings de oraciones.

Puedes obtener el modelo de confirmación entrenado desde este enlace.

```bash
python quality_control.py --raw_data_dir \
    --nli_model deberta-v3-base-tasksource-nli \
    --embedding_model all-mpnet-base-v2 \
    --classifier_model sbert_conflict_dict.pth \
    --selected_raw_data_path selected_data.json \
    --question_template_path question_templates.json \
    --output_path test_dataset.json \
    --relation_to_object relation_to_object.json\
    --qid_names qid_names.txt \
    --batch_size 32
```

## 📬 Contacto

Para cualquier pregunta o consulta, no dudes en abrir un issue o contactarnos en [suzhaochen0110@gmail.com].

## 🤝 Contribuciones

¡Damos la bienvenida a las contribuciones a ConflictBank! Si tienes alguna sugerencia o mejora, abre un pull request o contáctanos directamente.

## 📜 Licencia

Este proyecto está licenciado bajo la licencia CC BY-SA 4.0 - consulta el archivo LICENSE para más detalles.


## **📖 Citación

Por favor, cita nuestro artículo si utilizas nuestros datos, modelos o código. Por favor, también cita las publicaciones originales de los conjuntos de datos. 

```
@article{su2024conflictbank,
  title={Conflictbank: A benchmark for evaluating the influence of knowledge conflicts in llm},
  author={Su, Zhaochen and Zhang, Jun and Qu, Xiaoye and Zhu, Tong and Li, Yanshu and Sun, Jiashuo and Li, Juntao and Zhang, Min and Cheng, Yu},
  journal={arXiv preprint arXiv:2408.12076},
  year={2024}
}
```
