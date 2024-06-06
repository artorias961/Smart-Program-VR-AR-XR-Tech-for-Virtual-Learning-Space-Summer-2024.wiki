# Requirements

## Installing libraries for Python
We are going to need to install Miniforge and install a few packages. In the Miniforge terminal type in the following:
```python
pip install numpy
pip install flask
pip install scikit-learn
pip install llama-cpp-python
```
*NOTE: If you do not have Miniforge install, then click the MINIFORGE link. Follow the instructions then come back. Also, if you could not install "llama-cpp-python" then do "conda install llama-cpp-python"*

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








# Setting up llama Ai



To setup [llama](https://llama.meta.com), you ***MUST HAVE*** the GGUF, GitHub repository files, and python setup correctly. Anyways open [Visual Studio Code](https://code.visualstudio.com/download) where you application should look like the following:



<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/b3ea7b98-1150-4d99-9028-31059d739097">

*NOTE: Disregard the "Scaniverse_Dataset" and "Backup" folders*
</p>


Looking at **line 4**, we are going to modify the string and replace it with the llama chat GGUF file. My file path could be different than yours but in **line 4** I will change it to *generative_ai_docker_container/llama-2–7b-chat.Q2_K.gguf*. As you can see the following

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




# Reference

We are going to use [penkow](https://github.com/penkow/llama-docker) repository using llama 2 7b. 