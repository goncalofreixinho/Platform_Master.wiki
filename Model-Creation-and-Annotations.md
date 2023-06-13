**Script of the model developed by Developer**

The developer can develop a particular model in Python with the name he wants, where he needs to follow all the steps that are described in this documentation. With this, the process of creating this model script can be divided into two steps, which are the model load and the creation of the inference function.

# Load Model 

Regarding the loading of the model, the platform allows loading the model in two ways: 

**1 ->** The model can be loaded using the pipeline method of the Transformers library, which facilitates the loading and the use of pre-trained linguistic models.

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