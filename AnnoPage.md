AnnoPage is a document processing tool that allows detection of non-textual elements on a page, identification of their description within the text, creation of a short description, title, and list of keywords using LLM, and creation of their semantic vector representation (embedding). AnnoPage works similarly to PERO-OCR, has a similar structure, and uses some of its functionalities. At the same time, it is possible to use engines created within AnnoPage in PERO-OCR, which allows for easy use together with text recognition.

## Available engines and models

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


