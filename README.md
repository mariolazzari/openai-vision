# OpenAI Vision

## Vision API essentials

### Setting up the API

```py
import base64

import click
from openai import OpenAI

client = OpenAI()

with open("rex-microcontrollers-mug-black.jpg", "rb") as f:
    file_content = f.read()
    base64_image = base64.b64encode(file_content).decode("utf-8")

response = client.chat.completions.create(
    model="gpt-4-vision-preview",
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:image/jpeg;base64,{base64_image}",
                    },
                },
            ],
        }
    ],
    max_tokens=300,
)
try:
    click.secho(response.choices[0].message.content, fg="cyan")
except:
    print(response.choices[0].message.content)
```

### Vision API basics

```py
import base64
import click
from openai import OpenAI

client = OpenAI()

IMAGE_URL =  "https://binaryville.com/images/products/rex-microcontrollers-mug-black.jpg"

with open("rex-microcontrollers-mug-black.jpg", "rb") as f:
    file_content = f.read()
    base64_image = base64.b64encode(file_content).decode("utf-8")

response = client.chat.completions.create(
    model="gpt-4-vision-preview",
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": "What colors are used in this mug?",
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": IMAGE_URL,
                    },
                },
            ],
        }
    ],
    max_tokens=300,
)
try:
    click.secho(response.choices[0].message.content, fg="cyan")
except:
    print(response.choices[0].message.content)
```

### Vision API prompts

```py
import base64
import click
from openai import OpenAI

client = OpenAI()

IMAGE_URL =  "https://binaryville.com/images/products/rex-microcontrollers-mug-black.jpg"

with open("rex-microcontrollers-mug-black.jpg", "rb") as f:
    file_content = f.read()
    base64_image = base64.b64encode(file_content).decode("utf-8")

response = client.chat.completions.create(
    model="gpt-4-vision-preview",
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": 'I need to know if this matches my mug-set. What colors are used in this mug? Output should be JSON list: ["color1", "color2"]',
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": IMAGE_URL,
                    },
                },
            ],
        }
    ],
    max_tokens=300,
)
try:
    click.secho(response.choices[0].message.content, fg="cyan")
except:
    print(response.choices[0].message.content)
```

### Challenge: Ecommerce description

```py
import click
from openai import OpenAI

client = OpenAI()

PROMPT = """You are an e-commerce marketing expert. Here are some mugs. 
Create short, appealing descriptions for them for our e-commerce website. 
Output should only contain a JSON list of of strings containing descriptions.
"""

response = client.chat.completions.create(
    model="gpt-4-vision-preview",
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": PROMPT,
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": "https://www.binaryville.com/images/products/fred-0s1s-mug-black.jpg",
                    },
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": "https://www.binaryville.com/images/products/dolores-compute-mug-black.jpg",
                    },
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": "https://www.binaryville.com/images/products/bubbles-gumball-mug-black.jpg",
                    },
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": "https://www.binaryville.com/images/products/rex-microcontrollers-mug-black.jpg",
                    },
                },
            ],
        }
    ],
    max_tokens=300,
)
try:
    click.secho(response.choices[0].message.content, fg="cyan")
except:
    print(response.choices[0].message.content)
```
