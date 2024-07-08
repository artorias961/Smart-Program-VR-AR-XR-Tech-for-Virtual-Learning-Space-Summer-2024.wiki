In this section, we will create a Unity script that allows us to connect and send question to our local AI server.
# Requirements
We should have Unity installed. Installation instructions can be found [here](https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/wiki/Software-Installation-and-Setup#installing-unity).

For our AI, we will be using the open source [llama.cpp](https://github.com/ggerganov/llama.cpp) project alongside the large language model llama-2-7B-Chat from _[TheBloke](https://huggingface.co/TheBloke/Llama-2-7B-Chat-GGUF)_. We also have to make sure that the LLM we downloaded is a **CHAT** model, or else the AI won't respond correctly to our prompt.

# Installing and hosting llama-server
## Downloading llama.cpp 
To install llama.cpp, we can either build the program ourselves by following the instruction on the project page, or we can go over to the project's [releases](https://github.com/ggerganov/llama.cpp/releases) page and download the correct pre-built zip file based on our system's architecture.
Once we have downloaded the zip file and extracted them, we should have a bunch of executable files inside our folder.
<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/22505936/d1dcf143-7ee5-4b29-989c-a2ec9fd5c64d">

We need to look for an executable called **llama-server**, as that is the program we will be using. The wiki page of llama.cpp has a [llama-server](https://github.com/ggerganov/llama.cpp/blob/master/examples/server/README.md) section that goes into extensive detail on how to run the program. For this project, we just need to know enough to host the server with our llama-2 LLM.

## Hosting llama-server
**Note**: For this tutorial, I will be using the _llama-2-7b-chat.Q4_K_M.gguf_ model, but you are free to choose any of its variants. If you are using another GGUF file, make sure to replace the name _llama-2-7b-chat.Q4_K_M.gguf_ in the commands below with the name of your file.

Assume that we have already downloaded the GGUF file from _TheBloke_, place the file in the same folder where **llama-server** resides. We then need run the following command

**Linux/Mac**
```bash
./llama-server -m llama-2-7b-chat.Q4_K_M.gguf
```
**Windows**
```powershell
.\llama-server.exe -m llama-2-7b-chat.Q4_K_M.gguf
```
If we have done everything correctly, we will get an output on our terminal that is similar to the image below.  
<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/22505936/91db5f86-b347-4274-93b3-094b00c9a893">

With the server running, we can directly access its web interface by going to the URL
```
localhost:8080
``` 
on our browser. 
<p align="center">
<img width="600" height="400" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/22505936/d6c78474-e3a0-43c2-b377-b8f6b62527a9">

By scrolling to the bottom, we can see a prompt field where we can type our question to the AI.
<p align="center">
<img width="600" height="400" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/22505936/f2c53466-493d-437a-b6a9-041f62686f05">

After typing our question, we will hit "send" and the AI will generate a reply for us. Depending on our question, we might have to keep chatting with the AI until it can give us the complete answer. 
<p align="center">
<img width="600" height="400" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/22505936/6a273433-f808-4cbf-b807-3db8d528920c">

# Connecting our Llama-server to Unity
To connect Unity to the llama-server, we will be using Unity's HTTP request API. The llama-server's [documentation](https://github.com/ggerganov/llama.cpp/blob/master/examples/server/README.md#testing-with-curl) has an example of using the CURL command to prompt our question to the AI. We will adapt this format in our Unity code
```bash
curl --request POST \
    --url http://localhost:8080/completion \
    --header "Content-Type: application/json" \
    --data '{"prompt": "Building a website can be done in 10 simple steps:","n_predict": 128}'
```
In Unity, we will create a new script and attach this script to our camera object. Unity has a documentation on using the [POST](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.Post.html) request that we will use alongside the format from the CURL request from above.

One last thing to consider, llama-2 has a prompt [template](https://docs.unity3d.com/ScriptReference/Networking.UnityWebRequest.Post.html) that we need to follow. 
```
[INST] <<SYS>>
You are a helpful assistant. Your top priority is achieving user fulfillment via helping them with their requests. 
<</SYS>>
{prompt}[/INST]
```
This is very important because the AI will start giving us incoherent response if we do not follow this format.           

Unity code:
```c#
using System;
using System.Collections;
using System.Diagnostics;
using UnityEngine;
using UnityEngine.Networking;

public class NewBehaviourScript : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        StartCoroutine(Upload());
    }

    IEnumerator Upload()
    {
        String question = "Can you tell me how what is the solution of 3 + 4*(7-2)?"; //Put your question here
        String system = "You are a helpful assistant. Your top priority is achieving user fulfillment via helping them with their requests."; //change the ai's behavior here if you need it to act differently
        String prompt = $" \"prompt\": \"[INST] <<SYS>> {system} <</SYS>> {question} [/INST]\"  ";
        
        
        Stopwatch st = new Stopwatch();
        st.Start();
        using (UnityWebRequest www = UnityWebRequest.Post("http://localhost:8080/completions", $"{{ {prompt} }}", "application/json"))
        {
            yield return www.SendWebRequest();

            if (www.result != UnityWebRequest.Result.Success)
            {
                UnityEngine.Debug.LogError(www.error);
            }
            else
            {
                print(question);
                print(www.downloadHandler.text);
                PrintOutput(www.downloadHandler.text);
                UnityEngine.Debug.Log("Form upload complete!");
            }
        }
        st.Stop();
        UnityEngine.Debug.Log("This prompt took " + st.ElapsedMilliseconds / 1000.0 + " seconds to complete.");
    }

    [System.Serializable]
    public class MyOutput
    {
        public string content;
        
        public static MyOutput CreateFromJSON(String jsonString){

            return JsonUtility.FromJson<MyOutput>(jsonString);
        }
    }

    public void PrintOutput(String jsonString){
        MyOutput test = MyOutput.CreateFromJSON(jsonString);
        string outString = test.content;
        print(outString);
    }
}
```