AnnoPage is a document processing tool that allows detection of non-textual elements on a page, identification of their description within the text, creation of a short description, title, and list of keywords using LLM, and creation of their semantic vector representation (embedding). 
AnnoPage works similarly to PERO-OCR, has a similar structure, and uses some of its functionalities. 
At the same time, it is possible to use engines created within AnnoPage in PERO-OCR, which allows for easy use together with text recognition.

## Running AnnoPage

AnnoPage is a command-line tool designed for processing non-textual elements in document images.
Before running AnnoPage, ensure that Python and all dependencies listed in the [requirements.txt](#) file are installed.
AnnoPage operates on batches of images, meaning that the input paths has to be directories, not individual files (with the exception of the configuration file).
Processing requires a configuration file that defines the processing parameters and, when applicable, specifies the trained models to be used. 
[A predefined configuration file and a trained model for non-textual elements detection are available for download](https://nextcloud.fit.vutbr.cz/s/WfAjWjtWs9jk5JZ).
The configuration contains settings for detecting non-textual elements, generating image captions via ChatGPT, and creating semantic embeddings.
Further details about the configuration options and setup requirements are provided in the following section.
Once the environment and configuration are prepared, AnnoPage can be executed with the following command:

```bash
python user_scripts/parse_folder.py \
  --config=/path/to/config.ini \
  --input-image-path=/path/to/dir/with/input/images \
  --input-alto-path=/path/to/dir/with/input/alto_xmls \
  --output-alto-path=/path/to/dir/with/output/alto_xmls \
  --output-render-path=/path/to/dir/with/output/renders \
  --output-embeddings-path=/path/to/dir/with/output/embeddings \
  --embeddings-jsonlines
```

## Outputs

AnnoPage produces two main types of outputs: ALTO XML and JSON with embeddings.
Examples of both types of outputs are shown below.

### ALTO XML

### Embeddings JSON

## Configuration

Configaration contains definition of engines that will be applied on the document.
Here is an example configuration that uses non-textual object detection, image captioning via ChatGPT, and semantic embedding generation using  CLIP model:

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
MAX_ATTEMPTS = 3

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

### Prompt Settings

Example of JSON with prompt settings for ChatGPT:
```json
{
  "model": "gpt-4o-mini",
  "text": "For the given image, provide details about its content in JSON format with keys: \"caption_en\", \"caption_cz\", \"topics_en\", \"topics_cz\", \"color_en\", \"color_cz\". Do not include markdown or any other sequence, return just the JSON. Values of \"caption_en\" and \"caption_cz\" should be a full sentences describing the image in english and czech, respectively. Values of \"topics_en\" and \"topics_cz\" should be comma-separated lists of topics in english and czech, respectively. Select the \"color_en\" and \"color_cz\" from the following list according to the appearance of the image in english and czech: [black-and-white, grayscale, duotone, color] and [černobílý, šedotónový, dvojbarevný, barevný].",
  "max_tokens": 500
}
```

### Image captioning JSON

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

### Usage in PERO-OCR

Engines implemented in AnnoPage can also be used in PERO-OCR.
In that case, it is needed to define `RUN_OPERATIONS = yes` in the `PAGE_PARSER` section of the configuration file:

```ini
[PAGE_PARSER]
...
RUN_OPERATIONS = yes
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


