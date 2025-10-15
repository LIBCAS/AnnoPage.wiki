AnnoPage is a document processing tool that allows detection of non-textual elements on a page, identification of their description within the text, creation of a short description, title, and list of keywords using LLM, and creation of their semantic vector representation (embedding). AnnoPage works similarly to PERO-OCR, has a similar structure, and uses some of its functionalities. At the same time, it is possible to use engines created within AnnoPage in PERO-OCR, which allows for easy use together with text recognition.

## Running AnnoPage

### Processing images

1. Download [model and configuration file](https://nextcloud.fit.vutbr.cz/s/X86njDqMAbd7ero).
2. Extract the downloaded ZIP file.
3. Enter your OPENAI API KEY to `config.ini` (line 17) or to a text file named `api_key.txt`. If you don't want to run image captioning via OPENAI/ChatGPT, you can comment out this section in the `config.ini`. You can also comment out the section regarding creating embeddings using CLIP.
4. Run:
```bash
python user_scripts/parse_folder.py \
  --config=config.ini \
  --input-image-path=/path/to/dir/with/images \
  --output-xml-path=/path/to/dir/with/page_xmls \ 
  --output-alto-path=/path/to/dir/with/alto_xmls \
  --output-render-path=/path/to/dir/with/renders \
  --output-embeddings-path=/path/to/dir/with/embeddings \
  --jsonlines
```

### Embedding images

1. Do steps 1. and 2. from the previous section.
2. Run:
```bash
python user_scripts/embed_images.py \
  --image=/path/to/image.jpg \
  --page-xml=/path/to/page.xml \
  --output=/path/to/output.jsonl \
  --precision=6 \
  --device=cuda \
  --jsonlines \
```


## Configuration

Configaration contains definition of engines that will be applied on the document.
Here is an example configuration that uses non-text object detection, image captioning via ChatGPT, and semantic embedding generation using  CLIP model:

```ini
[LAYOUT_PARSER_1]
METHOD = LAYOUT_YOLO
MODEL_PATH = /path/to/trained/yolo/checkpoint.pt
USE_CPU = no
DETECTION_THRESHOLD = 0.2
IMAGE_SIZE = 1024

[OPERATION_1]
METHOD = GPT_IMAGE_CAPTIONING
API_KEY = OPENAI_API_KEY
PROMPT_SETTINGS = /path/to/prompt/settings.json
CATEGORIES = ["Photograph", "Geometric drawing", "Graph", "Caricature and comics", "Map", "Image", "Other technical drawing", "Floor plan", "Diagram"]
NUM_PROCESSES = 4

[OPERATION_2]
METHOD = CLIP_EMBEDDING
MODEL = clip-ViT-L-14
PRECISION = 4
```
In this example, several values need to be set in order for the configuration to be usable:
* `MODEL_PATH`: path to YOLO model checkpoint,
* `DETECTION_THRESHOLD`: confidence detection threshold of the YOLO model (for more information see [Traning models](Training-models)),
* `API_KEY`: either OPENAI API key or path to a text file where the first line contains the OPENAI API key,
* `PROMPT_SETTINGS`: path to a JSON file with prompt settings (see example below).

Example of JSON with prompt settings for ChatGPT:
```json
{
    "model": "gpt-4o-mini",
    "text": "For the given image, provide details about its content in JSON format with keys: \"caption_en\", \"caption_cz\", \"topics_en\", \"topics_cz\", \"color_en\", \"color_cz\". Do not include markdown or any other sequence, return just the JSON. Values of \"caption_en\" and \"caption_cz\" should be a full sentences describing the image in english and czech, respectively. Values of \"topics_en\" and \"topics_cz\" should be comma-separated lists of topics in english and czech, respectively. Select the \"color_en\" and \"color_cz\" from the following list according to the appearance of the image in english and czech: [black-and-white, grayscale, duotone, color] and [černobílý, šedotónový, dvojbarevný, barevný].",
    "max_tokens": 500
}
```

**IMPORTANT NOTE**: The engine for prompting ChatGPT expects the results to be a JSON which is then parsed to internal structures.
The JSON must follow this structure:
```json
{
  "caption_en": "string or null",
  "caption_cz": "string or null",
  "topics_en": "string or null",
  "topics_cz": "string or null",
  "color_en": "string or null",
  "color_cz": "string or null"
}
```


## Integration in python

This exapmle shows how to use the pipeline provided by AnnoPage package.
Class `PageLayout` stores recognized elements of the document and it is implemented within PERO-OCR.
The pipeline itself is represented by class `PageParser` and it is initialized with a configuration file.
The pipeline then takes an image and current page layout and updates the page layout through engines defined in the configuration file.

```python
import os
import configparser
import cv2
import numpy as np
from pero_ocr.core.layout import PageLayout
from anno_page.core.page_parser import PageParser

# Read config file.
config_path = "./config_file.ini"
config = configparser.ConfigParser()
config.read(config_path)

# Init the pipeline. 
# You have to specify config_path to be able to use relative paths inside the config file.
page_parser = PageParser(config, config_path=os.path.dirname(config_path))

# Read the document page image.
input_image_path = "page_image.jpg"
image = cv2.imread(input_image_path, 1)

# Init empty page content. 
# This object will be updated by the pipeline. Here, id can be any string and it is used to identify the page.
page_layout = PageLayout(id=input_image_path, page_size=(image.shape[0], image.shape[1]))

# Process the image by the pipeline
page_layout = page_parser.process_page(image, page_layout)

# Save ALTO XML.
page_layout.to_altoxml('output_ALTO.xml')

# Save embeddings to JSON
with open(embeddings_path, 'w') as file:
  file.write(page_layout.embedding_data.model_dump_json(indent=2) + "\n")

# Save embeddings to JSON Lines
with open(embeddings_path, 'w') as file:
  file.write(page_layout.embedding_data.model_dump_jsonlines() + "\n")
```


