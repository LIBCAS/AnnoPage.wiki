AnnoPage is a document processing tool that allows detection of non-textual elements on a page, identification of their description within the text, creation of a short description, title, and list of keywords using LLM, and creation of their semantic vector representation (embedding). 
AnnoPage works similarly to PERO-OCR, has a similar structure, and uses some of its functionalities. 
At the same time, it is possible to use engines created within AnnoPage in PERO-OCR, which allows for easy use together with text recognition.

## Running AnnoPage

AnnoPage is a command-line tool designed for processing non-textual elements in document images.
AnnoPage operates on batches of images, meaning that the input paths has to be directories, not individual files (with the exception of the configuration file).
Processing requires a configuration file that defines the processing parameters and, when applicable, specifies the trained models to be used. 
[A predefined configuration files and a trained model for non-textual elements detection are available in models directory](https://github.com/LIBCAS/AnnoPage/tree/main/models).
The configuration contains settings for detecting non-textual elements, generating image captions via ChatGPT, and creating semantic embeddings.
Further details about the configuration options and setup requirements are provided in the following section.
Once the environment and configuration are prepared, AnnoPage can be executed with the following command:

```bash
python user_scripts/parse_folder.py \
  --config=/path/to/config.ini \
  --llm-api-aliases-path=/path/to/llm_api_aliases.json \
  --input-image-path=/path/to/dir/with/input/images \
  --input-alto-path=/path/to/dir/with/input/alto_xmls \
  --input-metadata-path=/path/to/metadata.json \
  --output-alto-path=/path/to/dir/with/output/alto_xmls \
  --output-render-path=/path/to/dir/with/output/renders \
  --output-embeddings-path=/path/to/dir/with/output/embeddings \
  --embeddings-jsonlines
```

## Inputs

### Configuration

Configuration contains definition of engines that will be applied on the document.
Here is an example configuration that uses non-textual object detection, image captioning via ChatGPT, and semantic embedding generation using  CLIP model:

```ini
[OPERATION_1]
METHOD = YOLO_DETECTION
MODEL_PATH = /path/to/yolo/model.pt
DETECTION_THRESHOLD = 0.283
IMAGE_SIZE = 1024

[OPERATION_2]
METHOD = GPT_IMAGE_CAPTIONING
API_KEY = OPENAI_API_KEY
PROMPT_SETTINGS = /path/to/prompt/settings.json
CATEGORIES = ["Photograph", "Geometric drawing", "Graph", "Caricature and comics", "Map", "Image", "Other technical drawing", "Floor plan", "Diagram"]
NUM_PROCESSES = 4
MAX_ATTEMPTS = 3

[OPERATION_3]
METHOD = CLIP_IMAGE_EMBEDDING
MODEL = clip-ViT-L-14
PRECISION = 4
```
In this example, several values need to be set in order for the configuration to be usable:
* `MODEL_PATH`: path to YOLO model checkpoint,
* `DETECTION_THRESHOLD`: confidence detection threshold of the YOLO model (for more information see [Traning models](Training-models)),
* `API_KEY`: either OPENAI API key or path to a text file where the first line contains the OPENAI API key,
* `PROMPT_SETTINGS`: path to a JSON file with prompt settings (see example below).

#### Prompt Settings

The prompt settings for ChatGPT are defined in a JSON file. 
The JSON file contains specification of the model to be used, definition of the prompt, and the maximum number of tokens in the response.
The prompt text can be either a single string used for each category or a dictionary where keys are category names and values are the corresponding prompts.
You can also use ``default`` key which is used when a prompt is not defined for a particular category.
In all cases, the prompt is used as a [jinja template](https://jinja.palletsprojects.com/en/stable/templates/), where placeholders can be used to insert information about the element's category and page metadata.
The category of the non-textual element can be inserted using the `{{ category }}` placeholder and the page metadata can be accessed using their name specified in the metadata JSON (see Metadata specification section).
The output of the prompt has to be a valid JSON following the structure defined in the next section.

Example of JSON with prompt settings for ChatGPT:
```jsonc
{
  "api": "https://openrouter.ai/api/v1/chat/completions",  // optional; user can specify either full URL or a name from llm_api_aliases.json (see below)
  "model": "gpt-4o-mini",
  "text": {
    "image": "Describe the following image ...",
    "photograph": "For the provided photograph, generate ...",
    "default": "Caption the attached picture using ..."
  }
  "max_tokens": 500
}

```

Na example of such file currently used within AnnoPage project can be found in [resources](https://github.com/LIBCAS/AnnoPage/tree/main/resources) directory.

#### Image captioning JSON

The engine for prompting ChatGPT expects the results to be a JSON which is then parsed to internal structures.
The JSON must follow this structure:
```json
{
  "description_en": "string or null",
  "description_cz": "string or null",
  "caption_en": "string or null",
  "caption_cz": "string or null",
  "topics_en": "string, list of strings or null",
  "topics_cz": "string list of strings or null",
  "color_en": "string or null",
  "color_cz": "string or null"
}

```

### LLM API aliases

This file contains aliases for the LLM API for user convenience. An example of this file can be found in [resources](https://github.com/LIBCAS/AnnoPage/tree/main/resources). The content of this file looks like this:

```jsonc
[
    {
        "aliases": ["openai", "chatgpt"],                                // aliases used in config.ini/image_captioning_prompt.json
        "urls": {
            "base": "https://api.openai.com",                            // base URL of the API service; probably not being used anywhere right now
            "completions": "https://api.openai.com/v1/chat/completions"  // completions API URL used within processing engines
        }
    },
    {
        "aliases": ["openrouter"],
        "urls": {
            "base": "https://openrouter.ai/api",
            "completions": "https://openrouter.ai/api/v1/chat/completions"
        }
    },
    {
        "aliases": ["cerit", "e-infra"],
        "urls": {
            "base": "https://llm.ai.e-infra.cz",
            "completions": "https://llm.ai.e-infra.cz/v1/chat/completions"
        }
    },
    // ...
]
```

### Metadata

When generating image captions using ChatGPT, it is possible to include additional metadata about the page and use them in the prompts.
The metadata are specified in a JSON file containing page names as keys and dictionaries of metadata as values.
An example of such a JSON file is shown below:

```jsonc
{
  "page_image_001.jpg": {
    "title": "Orbis Pictus",
    "author": "John Amos Comenius",
    "publication_year": 1658,
    // ...
  }, 
  // ...
}
```

## Outputs

AnnoPage produces two main types of outputs: ALTO XML and JSON with embeddings.
Examples of both types of outputs are shown below.

### ALTO XML

When exporting to ALTO XML, AnnoPage typically adds information to the `PrintSpace` and `Tags` elements.
The `PrintSpace` element contains data about individual detected non-textual objects, while the `Tags` element stores metadata related to those objects.

Within `PrintSpace`, the tool inserts a `ComposedBlock`, which includes attributes such as id, type, object's position and size. The block can also contain a `TAGREFS` attribute that links the element to corresponding metadata defined in `Tags`. Inside each `ComposedBlock`, there is a `GraphicalElement` describing the graphical object itself.

Within the `Tags` section, AnnoPage can add three types of elements: `LayoutTag`, `StructureTag`, and `OtherTag`.
The main element is `LayoutTag`, which contains a `MODS` record specifying the object’s type, dimensions, and content-related information (for example, a description).
The `LayoutTag` element then may contain links to associated `StructureTag` and `OtherTag` elements, both of which also include data encoded in `MODS`.
The `StructureTag` provides information related to the object that is directly present on the page, such as specifying lines which belong to a caption of the object.
The `OtherTag` contains information about lines that are related to the object, such as those referring to it.

```xml
<?xml version='1.0' encoding='utf-8'?>
<alto xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:mods="http://www.loc.gov/mods/v3" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.loc.gov/standards/alto/ns-v4#">
  ...
  <Tags>
    <LayoutTag ID="image_001" TYPE="Structural" LABEL="Image">
      <XmlData>
        <mods:mods ID="MODS_image_001">
          <mods:typeOfResource>still image</mods:typeOfResource>
          <mods:genre altRepGroup="genre-1" lang="eng">image</mods:genre>
          <mods:genre altRepGroup="genre-1" lang="cze">obrázek</mods:genre>
          <mods:physicalDescription>
            <mods:extent unit="pixels">265x507</mods:extent>
          </mods:physicalDescription>
          <mods:physicalDescription altRepGroup="color-1">
            <mods:form type="color" lang="eng">black-and-white</mods:form>
          </mods:physicalDescription>
          <mods:physicalDescription altRepGroup="color-1">
            <mods:form type="color" lang="cze">černobílý</mods:form>
          </mods:physicalDescription>
          <mods:abstract altRepGroup="abstract-1" lang="eng">The image features two vintage clocks, one standing tall and another lying down, showcasing intricate designs.</mods:abstract>
          <mods:abstract altRepGroup="abstract-1" lang="cze">Obrázek zobrazuje dva vintage hodiny, jedny stojí vztyčené a druhé leží, přičemž ukazují složité vzory.</mods:abstract>
          <mods:subject altRepGroup="subject-1">
            <mods:topic lang="eng">clocks, vintage, design, antiques</mods:topic>
          </mods:subject>
          <mods:subject altRepGroup="subject-1">
            <mods:topic lang="cze">hodiny, vintage, design, starožitnosti</mods:topic>
          </mods:subject>
          <mods:identifier type="uuid">uuid:35036292-78fc-42b1-85f8-5800cee2ed9a</mods:identifier>
          <mods:recordInfo>
            <mods:recordCreationDate>2025-10-17T11:40:10</mods:recordCreationDate>
            <mods:recordContentSource>Orbis Pictus</mods:recordContentSource>
            <mods:descriptionStandard>StandardNDK</mods:descriptionStandard>
            <mods:recordOrigin>machine-generated</mods:recordOrigin>
            <mods:recordInfoNote type="confidence">0.933</mods:recordInfoNote>
            <mods:recordIdentifier source="Orbis Pictus">uuid:c958ca8d-4a74-4a8d-acf0-50b571ec6c13</mods:recordIdentifier>
            <mods:languageOfCataloging>
              <mods:languageTerm authority="iso639-2b">eng</mods:languageTerm>
              <mods:languageTerm authority="iso639-2b">cze</mods:languageTerm>
            </mods:languageOfCataloging>
          </mods:recordInfo>
        </mods:mods>
      </XmlData>
    </LayoutTag>
    ...
  </Tags>
  <Layout>
    <Page ID="id_cc1bf118-6403-11e4-89a9-001b63bd97ba" PHYSICAL_IMG_NR="1" HEIGHT="5136" WIDTH="3674">
      <TopMargin HEIGHT="229" WIDTH="3674" VPOS="0" HPOS="0"/>
      <LeftMargin HEIGHT="5136" WIDTH="196" VPOS="0" HPOS="0"/>
      <RightMargin HEIGHT="5136" WIDTH="0" VPOS="0" HPOS="3674"/>
      <BottomMargin HEIGHT="0" WIDTH="3674" VPOS="5136" HPOS="0"/>
      <PrintSpace HEIGHT="4906" WIDTH="3477" VPOS="229" HPOS="196">
        ...
        <ComposedBlock ID="id_cc1bf118-6403-11e4-89a9-001b63bd97ba_CB0001" TYPE="Image" HEIGHT="507" WIDTH="265" VPOS="2859" HPOS="1532" TAGREFS="image_001">
          <GraphicalElement ID="image_001" HEIGHT="507" WIDTH="265" VPOS="2859" HPOS="1532"/>
        </ComposedBlock>
        ...
      </PrintSpace>
    </Page>
  </Layout>
</alto>
```

### Embeddings JSON

The embedding output is available in either JSON or JSONLines format.
In the JSON format, the file contains a list of objects, where each object includes:
* Metadata — such as the non-textual object ID, its type, processing information, and other relevant attributes.
* The embedding vector itself.

In the JSONLines format, each line represents a separate object containing the same data structure as in the JSON version.

```jsonc
[
  {
    "id": "uuid:333351b8-68ac-4115-b56f-db41ceb30265",
    "tag_id": "geometricDrawing_001",
    "page_uuid": "6ad28a70-1122-11e3-9439-005056825209",
    "category": "geometricDrawing",
    "processing_info": {
      "system": "AnnoPage",
      "version": "0.1",
      "datetime": "2025-10-17T11:40:00.035038",
      "model": "clip-ViT-L-14",
      "precision": 8
    },
    "embedding": [
      1.10674465,
      0.50070035,
      0.28315732,
      // ...
    ]
  },
  // ...
]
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

## Usage in PERO-OCR

Engines implemented in AnnoPage can also be used in PERO-OCR.
In that case, it is needed to define `RUN_OPERATIONS = yes` in the `PAGE_PARSER` section of the configuration file:

```ini
[PAGE_PARSER]
...
RUN_OPERATIONS = yes
```
