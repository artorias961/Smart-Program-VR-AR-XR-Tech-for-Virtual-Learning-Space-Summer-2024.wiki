# Requirements

## Installing libraries for Python
We are going to need to install Miniforge and install a few packages. In the Miniforge terminal type in the following:
```python
pip install numpy
pip install Flask
pip install scikit-learn
pip install llama-cpp-python
```
*NOTE: If you do not have Miniforge install, then click the MINIFORGE link. Follow the instructions then come back. Also, if you could not install "llama-cpp-python" then do "conda install llama-cpp-python"*

*NOTE 2: Installing the llama-cpp-python package requires a c++ build tools to be available on your system or else the installation will fail with an error. Linux and Mac should already have the build tools preinstalled, otherwise you can install them through your system's package manager. On Windows, you can download the MSVC build tools through Microsoft official [website](https://visualstudio.microsoft.com/visual-cpp-build-tools)*. Make sure to tick the check box "Desktop development with C++" on the installer. 

<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/22505936/b676bcb2-1651-4694-ab7f-e6018b431367">

The next thing you need to do is download the files from the GitHub repository. 

## Installing Ai Framework

We are going to use [Hugging Face](https://huggingface.co/docs/hub/en/gguf) where the website provide [GGUF](https://medium.com/@phillipgimmi/what-is-gguf-and-ggml-e364834d241c) files to let us check out metadata and tensors information (name, shape, and precision). Navigate to the website and type in the search bar ***Llama-2-7B-Chat-GGUF***, as you can see the following image:

<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/ef85d807-ac52-4649-b1ba-a9f6de1dddae">

*NOTE: I will be using TheBloke GGUF*
</p>

Give it a few minutes for the model to be downloaded. As you can see the following image:

<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/38cbb2d5-5841-43b8-8f1d-a4c20e3f4e44">

*NOTE: If you decide to download another model (llama 3 8b, llama 3 70b, chatgpt 4, etc), the download file will be significantly greater!!! Just make sure you download the "chat" version else you are most likely using a API format*
</p>


Once you have downloaded the GGUF file, drag the file to the file path of the other files you have downloaded. 








# Setting up llama docker container

To setup a llama docker container we are going to divide the workload into 3 different parts. One will focus on the llama CPU, how to host a website server, and then create the docker container that will have all the files.

## Setting up Llama CPU

To setup [llama](https://llama.meta.com), you ***MUST HAVE*** the GGUF, GitHub repository files, and python setup correctly. If you don't have the files downloaded then here *(just make sure you name the file "llama_cpu.py")*:
```python
from llama_cpp import Llama

# Put the location of to the GGUF model that you've download from HuggingFace here
model_path = "**path to the GGUF file**"

# Create a llama model
model = Llama(model_path=model_path)

# Prompt creation
system_message = "You are a helpful assistant"
user_message = "Generate a list of 5 funny dog names"

prompt = f"""<s>[INST] <<SYS>>
{system_message}
<</SYS>>
{user_message} [/INST]"""

# Model parameters
max_tokens = 100

# Run the model
output = model(prompt, max_tokens=max_tokens, echo=True)

# Print the model output
print(output)
```



Anyways open [Visual Studio Code](https://code.visualstudio.com/download) where you application should look like the following:



<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/b3ea7b98-1150-4d99-9028-31059d739097">

*NOTE: Disregard the "Scaniverse_Dataset" and "Backup" folders*
</p>


Looking at **line 4**, we are going to modify the string and replace it with the llama chat GGUF file. My file path could be different than yours but in **line 4** I will change it to *generative_ai_docker_container/llama-2–7b-chat.Q2_K.gguf* or *llama-2–7b-chat.Q2_K.gguf*. As you can see the following

<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/effce7b4-d476-42d7-b006-ce9ee3103280">

*NOTE: Depending on your file path, you will need to mess with the file location for line 4*
</p>



***To verify that your model works*** then you will need to open command prompt or the terminal. Navigate until you find the file called *llama_cpu.py*. Once you do that, you want to do the following:
```bash
python llama_cpu.py
```
*HINT: If you can't find llama_cpu.py then you are not in the correct directory path (folder)*

When you do the following command in the command prompt or terminal, you should see:



<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/7d8ed427-ddf0-41c5-806a-2d28aed1e781">

*NOTE: If you get an error when running the command, then you will need to mess with the file location for line 4. Save the file then run the command again until it works.*
</p>


With the same image, here is the output of the model:

<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/0c7fb4be-fe88-4015-867b-a58f48eb5cfa">
</p>


## Creating a localhost server

We are going to use the python library [Flask](https://flask.palletsprojects.com/en/3.0.x/) to host out website but we will focus more on the API section. If you do not have the file downloaded then here is the basic code you need for now:
```python
from flask import Flask, request, jsonify
from llama_cpp import Llama

# Create a Flask object
app = Flask("Llama server")
model = None


@app.route('/llama', methods=['POST'])
def generate_response():
    global model
    
    try:
        data = request.get_json()

        # Check if the required fields are present in the JSON data
        if 'system_message' in data and 'user_message' in data and 'max_tokens' in data:
            system_message = data['system_message']
            user_message = data['user_message']
            max_tokens = int(data['max_tokens'])

            # Prompt creation
            prompt = f"""<s>[INST] <<SYS>>
            {system_message}
            <</SYS>>
            {user_message} [/INST]"""
            
            # Create the model if it was not previously created
            if model is None:
                model_path = "./llama-2-7b-chat.Q2_K.gguf"
                model = Llama(model_path=model_path)
             
            # Run the model
            output = model(prompt, max_tokens=max_tokens, echo=True)
            
            return jsonify(output)

        else:
            return jsonify({"error": "Missing required parameters"}), 400

    except Exception as e:
        return jsonify({"Error": str(e)}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

Anyways, the server should be working. In Visual Studio Code, open the *terminal* and you are going to run the following command to make a localhost:
```bash
python llama_cpu_server.py
```
*NOTE: This is not your "normal" website like you browse everyday. Think of this website back of the 1990s where you need to send some word to get something out of it essentially you calling an API:). I recommend using [Postman](https://www.postman.com) or [Insomnia](https://insomnia.rest/download). Once you download this, you will need your Llama output (look at your terminal that had an ID)*


## Creating a Docker Container
Now we are going to create a simple docker container!!! We have the llama AI model and the website server to create a docker container. If you do not have the file download then here is the code:
```bash
# Use an official Python runtime as a parent image
FROM python

# Set the working directory in the container
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY ./llama_cpu_server.py /app/llama_cpu_server.py
COPY **your gguf model here** /app/**your gguf model here**

# Install any needed packages specified in requirements.txt
RUN pip install llama-cpp-python
RUN pip install Flask

# Expose port 5000 to the world outside this container
EXPOSE 5000

# Run app.py when the container launches
CMD ["python", "llama_cpu_server.py"]
```
*HINT: A reminder what docker does. Docker does not know anything until you feed it some information and give it commands what to do with this information. What we are going to do is find our server file path, llama AI model path, download the necessary python files, and give it computer commands to run all of this.*

To run the docker container, go to the terminal in VS Code and type in the following:
```bash
docker build -t llama-cpu-server .
docker run -p 5000:5000 llama-cpu-server
```


# Reference

We are going to use [penkow](https://github.com/penkow/llama-docker) repository using llama 2 7b. 