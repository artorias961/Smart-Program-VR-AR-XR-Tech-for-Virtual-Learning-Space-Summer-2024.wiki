WIP. Subjected to change.

Initial code
```c#
using System;
using System.Collections;
using System.Collections.Generic;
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
        String myPrompt = "\"What is the solution of 1 + 3?\"";
        //print("{ \"prompt\": " + myPrompt + "}");
        
        Stopwatch st = new Stopwatch();
        st.Start();
        using (UnityWebRequest www = UnityWebRequest.Post("http://localhost:8080/completions", "{ \"prompt\": " + myPrompt + "}", "application/json"))
        {
            yield return www.SendWebRequest();

            if (www.result != UnityWebRequest.Result.Success)
            {
                UnityEngine.Debug.LogError(www.error);
            }
            else
            {
                print(www.downloadHandler.text);
                MyOutput.PrintOutput(www.downloadHandler.text);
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

        public static void PrintOutput(String str){
            
            print(JsonUtility.FromJson<MyOutput>(str).content);
        }
    }
}
```

Want the code to use chat completion style like this curl command
```bash
$ curl http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{
"model": "gpt-3.5-turbo",
"messages": [
{
    "role": "system",
    "content": "You are a helpful assistant. Your top priority is achieving user fulfillment via helping them with their requests."
},
{
    "role": "user",
    "content": "Can you tell me what is electrical engineering?"
}
]
}'
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  1402  100  1109  100   293     34      9  0:00:32  0:00:31  0:00:01   252{"choices":[{"finish_reason":"stop","index":0,"message":{"content":"Of course! Electrical engineering is a field of engineering that deals with the design, development, and application of electrical systems, including electrical circuits, electronics, and electromagnetism. It is a broad field that encompasses a wide range of applications, including power generation and distribution, telecommunications, computer hardware and software, and medical devices, among others. Electrical engineers use mathematical and scientific principles to design and develop these systems, and they are responsible for ensuring that they are safe, efficient, and reliable. They often work in multidisciplinary teams, collaborating with other engineers and professionals to develop innovative solutions to complex problems. Is there anything else you would like to know about electrical engineering?<|im_end|>","role":"assistant"}}],"created":1719560312,"model":"gpt-3.5-turbo","object":"chat.completion","usage":{"completion_tokens":163,"prompt_tokens":77,"total_tokens":240},"id":"chatcmpl-yq8IU2isV78iUxHHUKxSNLioVsG4274v"}

```