AnnoPage is a document processing tool that allows detection of non-textual elements on a page, identification of their description within the text, creation of a short description, title, and list of keywords using LLM, and creation of their semantic vector representation (embedding). AnnoPage works similarly to PERO-OCR, has a similar structure, and uses some of its functionalities. At the same time, it is possible to use engines created within AnnoPage in PERO-OCR, which allows for easy use together with text recognition.

## Available models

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

## Integration


