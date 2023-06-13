**Script of the model developed by Developer**

The developer can develop a particular model in Python with the name he wants, where he needs to follow all the steps that are described in this documentation. With this, the process of creating this model script can be divided into two steps, which are the model load and the creation of the inference function.

# Load Model 

Regarding the loading of the model, the platform allows loading the model in two ways: 

**1 ->** The model can be loaded using the pipeline method of the Transformers library, which facilitates the loading and the use of pre-trained linguistic models.

**2 ->** Through a more "manual" method, where one can also use the Transformers library of Hugging Face or load the model that is on the developer's machine, specifying the name of the model to be used, as well as other important components for the use of that same model, such as the Tokenizer, among others.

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



