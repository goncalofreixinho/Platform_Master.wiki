**Script of the model developed by Developer**

The developer can develop a particular model in Python with the name he wants, where he needs to follow all the steps that are described in this documentation. With this, the process of creating this model script can be divided into two steps, which are the model load and the creation of the inference function.

# Load Model 

Regarding the loading of the model, the platform allows loading the model in two ways: 

**1 ->** The model can be loaded using the pipeline method of the Transformers library, which facilitates the loading and the use of pre-trained linguistic models. If you choose to use this approach, it is mandatory that the load part of the model is inside a def init() function.

**2 ->** Through a more "manual" method, where one can also use the Transformers library of Hugging Face or load the model that is on the developer's machine, specifying the name of the model to be used, as well as other important components for the use of that same model, such as the Tokenizer, among others.

If you choose option 1, here is an example of how you can do it. In this case the pipeline method from the Transformers library is used.

```
from transformers import pipeline
from typing import Tuple, List
import torch

def init():

   # Load the pre-trained template for text classification
    model = pipeline(
        "text-classification",
        model="distilbert-base-uncased-finetuned-sst-2-english",

    )
    # Return the loaded model
    return model
```

If you choose option 2, here is an example of how you can do it.


```
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification
from django.shortcuts import render
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
​
#Load the model and Tokenizer
model_name_or_path = "distilbert-base-uncased-finetuned-sst-2-english"
tokenizer = AutoTokenizer.from_pretrained(model_name_or_path)
model = AutoModelForSequenceClassification.from_pretrained(model_name_or_path)
```

Once the backend that will handle the data from this script imports this file, the model is loaded and stored in memory, so you can use one of the two options presented before.

# Inference Function

After the step of loading the model, the Developer needs to define the inference function according to a set of annotations found in the platform documentation. 

Importantly, each model type has a list of options that allow a web page to be created according to the inputs and outputs provided. If the Developer does not use any of these options, no web page will be generated.

**Text Classification Models**

These three annotations for the inference function will generate a Web Interface to Text Classification Models.

def inference(text: str) -> Tuple[int, List[float]]:

def inference(text: str) -> Tuple[str, List[float]]: 

def inference(text: str) -> Dict[str, Union[str,float]]:
   
**Question Answering Models**

For Question Answering models, you can use this annotation. Note that, you always need two input parameters, a context and a question.

def inference(context: str, question: str) -> Dict[str, str]:

**Text Generator Models**

In Text Generator models, it is necessary to define as a parameter, in the inference function, the maximum size that you want the generated text to be. 

def inference(prompt: str, max_length: int = 100) -> str:

**Image Classification Models**

These two annotations in the inference function allow generating Web interfaces of Image Classification Models.

def inference(image: bytes) -> Tuple[str, float]:

def inference(image: bytes) -> List[Tuple[str, List[float]]]:

**Object Detection Models**

You can use this annotation in the inference function for Object Detection Models.

def inference(image_bytes: bytes) -> List[Tuple[str, float, List[float]]]:

# Examples of models to test

N**OTE: Every time you use the pipeline method of the Transformers Library, you must pass the model as an argument to the inference function. Next we'll show some examples of this.**

**Text Classification Model**

Example 1:
```
from transformers import pipeline
from typing import Tuple, List
import torch


def init():

   # Load the pre-trained template for text classification
    model = pipeline(
        "text-classification",
        model="distilbert-base-uncased-finetuned-sst-2-english",

    )
    # Return the loaded model
    return model


def inference(text: str, model) -> Tuple[int, List[float]]:
    # Pass the input through the model to obtain the probabilities for all classes
    result = model(text)[0]
    predicted_class = result['label']
    probs = result['score']

    # Return the predicted class e and its probability
    return predicted_class, probs

```

Example 2: 
```
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification
from django.shortcuts import render
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt

# Load the model and tokenizer

model_name_or_path = "distilbert-base-uncased-finetuned-sst-2-english"
tokenizer = AutoTokenizer.from_pretrained(model_name_or_path)
model = AutoModelForSequenceClassification.from_pretrained(model_name_or_path)

def inference(text: str) -> Tuple[int, List[float]]:
    # Pre-process the text and code it for input to the model
    inputs = tokenizer(text, padding=True, truncation=True, return_tensors="pt")

    # Pass the input through the model to obtain the probabilities of each class
    outputs = model(**inputs)
    logits = outputs.logits
    probs = torch.softmax(logits, dim=-1).detach().tolist()[0]

    # Obtain the class with the highest probability (0 = negative, 1 = positive)
    predicted_class = int(torch.argmax(logits, dim=-1))

    # Return the expected class and the probabilities of each class
    return predicted_class, probs

```

**Question Answering Model**

Example 1:

```
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification
from django.shortcuts import render
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt

# Load the model and tokenizer

model_name_or_path = "distilbert-base-uncased-finetuned-sst-2-english"
tokenizer = AutoTokenizer.from_pretrained(model_name_or_path)
model = AutoModelForSequenceClassification.from_pretrained(model_name_or_path)

def inference(text: str) -> Tuple[int, List[float]]:
    # Pre-process the text and code it for input to the model
    inputs = tokenizer(text, padding=True, truncation=True, return_tensors="pt")

    # Pass the input through the model to obtain the probabilities of each class
    outputs = model(**inputs)
    logits = outputs.logits
    probs = torch.softmax(logits, dim=-1).detach().tolist()[0]

    # Obtain the class with the highest probability (0 = negative, 1 = positive)
    predicted_class = int(torch.argmax(logits, dim=-1))

    # Return the expected class and the probabilities of each class
    return predicted_class, probs

```
**Text Generator Model**

Example 1:

```
from django.shortcuts import render
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
from transformers import pipeline


def init():
    # Load the pre-trained model for text generation
    model = pipeline(
        "text-generation",
        model="gpt2",
    )
    # Retornar o modelo carregado
    return model

# Define the inference function
def inference(prompt: str, model, max_length: int = 100) -> str:
    # Generate text from the prompt using the pipeline
    generated_text = model(prompt, max_length=max_length, do_sample=True, top_k=50, top_p=0.95)[0]['generated_text']

    # Return the generated text
    return generated_text

```

Example 2:

```
from django.shortcuts import render
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
import torch
from transformers import GPT2Tokenizer, GPT2LMHeadModel

# Load the model and tokenizer
model_name_or_path = "gpt2"
tokenizer = GPT2Tokenizer.from_pretrained(model_name_or_path)
model = GPT2LMHeadModel.from_pretrained(model_name_or_path)


# Define the inference function
def inference(prompt: str, max_length: int = 100) -> str:
    # Coding the prompt for input in the model
    input_ids = tokenizer.encode(prompt, return_tensors='pt')

    # Generate text from the prompt
    sample_output = model.generate(input_ids, max_length=max_length, do_sample=True, top_k=50, top_p=0.95)

    # Decoding the output into readable text
    generated_text = tokenizer.decode(sample_output[0], skip_special_tokens=True)

    # Return the generated text
    return generated_text

```

**Image Classification Model**

Example 1:
```
from django.shortcuts import render
from django.http import JsonResponse
import torch
from django.views.decorators.csrf import csrf_exempt
import torchvision.transforms as transforms
from PIL import Image
from transformers import ViTFeatureExtractor, ViTForImageClassification


# Load the model and the feature extractor
model_name_or_path = "google/vit-base-patch16-224"
feature_extractor = ViTFeatureExtractor.from_pretrained(model_name_or_path)
model = ViTForImageClassification.from_pretrained(model_name_or_path)

# Define the image pre-processing transformations
transform = transforms.Compose([
    transforms.Resize(224),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(
        mean=[0.5, 0.5, 0.5],
        std=[0.5, 0.5, 0.5]
    )
])

# Define the inference function
def inference(image: bytes) -> Tuple[str, float]:
    # Load the image and pre-process it
    img = Image.open(image_bytes).convert('RGB')
    img_t = transform(img)
    inputs = feature_extractor(images=img_t, return_tensors='pt')
    outputs = model(**inputs)

    # Get the target class
    logits = outputs.logits

    predicted_class_idx = logits.argmax(-1).item()
    label = model.config.id2label[predicted_class_idx]
   
    return label

```

**Object Detection Model**

```
from typing import List, Tuple, get_type_hints
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
from django.shortcuts import render
import io
from PIL import Image
import torch
import torchvision.transforms as T
from torchvision.models.detection import fasterrcnn_resnet50_fpn

# Load the pre-trained model
model = fasterrcnn_resnet50_fpn(pretrained=True)
model.eval()

# Define Inference Function
def inference(image_bytes: bytes) -> List[Tuple[str, float, List[float]]]:
    # Load the image from bytes and convert to RGB format
    image = Image.open(io.BytesIO(image_bytes)).convert("RGB")

    # Transform the image to the format expected by the model
    transform = T.Compose([T.ToTensor()])
    image_tensor = transform(image)

    # Run the image through the model to get the detections
    with torch.no_grad():
        outputs = model([image_tensor])

    # Process the results and return a list of detections
    detections = []
    for i, (box, score, class_id) in enumerate(zip(outputs[0]['boxes'], outputs[0]['scores'], outputs[0]['labels'])):
        if score > 0.5:  # Filtrar detecções com uma pontuação maior que 0.5
            x1, y1, x2, y2 = box.tolist()
            bbox = [x1, y1, x2, y2]
            class_name = str(class_id.item()) 
            detections.append((class_name, score.item(), bbox))

    return detections

```