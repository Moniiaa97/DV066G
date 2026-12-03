# Assignment 3 – AI Coding Assistant

## Purpose
The purpose of this assignment is to explore how an integrated AI coding assistant can help with software development.

## Tools and models
We used Visual Studio Code with Continue and Ollama. The models used were Gemma 3:1b and Llama 3.2:1b.

* Visual Studio Code
* Continue
* Ollama
* Gemma 3:1b
* Llama 3.2:1b
* Python

## Project and method
We connected Continue to Ollama using the config.yaml file. We created three text files with different game-related reports containing a bug report, a question and a feature request. The files can be found in the reports folder. We asked the models to generate a Python program that classifies the reports and saves the results in a CSV file. Three text files were created containing a bug report, a question and a feature request. The files can be found in the reports folder.

We used the following prompt:
Create a simple Python program in main.py using chat_ollama and add_to_csv from LLMcalls.py. Read all text files in the reports folder and classify them as Bug, Question or Feature request using gemma3:1b/llama3.2:1b. Save the filename and classification in results.csv inside the reports folder. Use a main guard for multiprocessing. Keep the code simple and beginner-friendly.


## Results

### Gemma 3:1b
Gemma generated Python code but did not follow all the instructions. The model hallucinated by suggesting incorrect libraries and commands. It did not use the existing functions from LLMcalls.py and saved the CSV file in the wrong location.
See the screenshots for the generated output.

### Llama 3.2:1b
**First try**
Llama had problems with tool calling and got stuck in a repetition loop. It kept repeating the same information instead of generating Python code.
See the screenshots for the generated output.
Both models took a long time to generate responses but llama took significantly much longer and neither completed the task correctly. 
During the first attempt with Llama 3.2:1b the prompt still referred to Gemma by mistake. This was noticed afterwards and a second attempt was planned with a corrected prompt.

**Second try**
A second attempt was made with the corrected prompt. This time Llama generated over 500 lines of code but still failed to follow the instructions. The model hallucinated functions that did not exist in LLMcalls.py and repeated several parts of the code. The generated code was unnecessarily complex and did not solve the task. The model also took around 40 minutes to generate the response and the laptop ran out of battery during the process. See the screenshots for the output. 


## Reflection
The integration of Ollama and Continue worked well since we could ask questions and generate code directly in VS Code without switching between applications. This could make programming easier and save time. It was also easy to switch between different models.

However both models were slow and struggled to follow instructions. Llama got stuck in a repetition loop while Gemma hallucinated and generated incorrect code. We used the same prompt for both models but later noticed that the prompt given to Llama still mentioned Gemma. This was a mistake on our part and might have confused the model. However we cannot be sure if this caused the repetition loop. Even after correcting the prompt Llama failed to generate useful code. This tells us that the incorrect model name in the first prompt was not the only problem. The small model size and difficulties with tool calling could also have affected the results.

The poor results could mainly be because of the small model sizes. The results also depend on how well the coding assistant provides information about the project to the model. Even a good model can give poor results if the assistant does not provide enough context.

Although we do not have the hardware capacity to test larger models it is possible that more advanced models could generate better code and follow instructions more accurately. Without further testing it is difficult to know how much the coding assistant itself affected the results.But overall even larger models can make mistakes and hallucinate and this is why developers should always review and test the generated code before using it.


## Screenshots
Screenshots of the process and the output from both models can be found in the repository. Screenshots of the process can be found in the screenshots folder.The full outputs from both models can be found in the outputs folder.