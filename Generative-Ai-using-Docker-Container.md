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

We are going to use [Hugging Face](https://huggingface.co/docs/hub/en/gguf) where the website provide GGUF files to let us check out metadata and tensors information (name, shape, and precision).








# Setting up llama Ai

To setup [llama](https://llama.meta.com), open the Command Terminal and navigate to the directory path of the folder you download. Once you are in the path then, type:
```bash
python llama_cpu.py
```
*HINT: If you can't find llama_cpu.py then you are not in the correct directory path (folder)*

He is an image what you should see after typing the command prompt:









# Reference

We are going to use [penkow](https://github.com/penkow/llama-docker) repository using llama 2 7b. 