

[Reference](https://learn.adafruit.com/adafruit-esp32-s2-feather/arduino-ide-setup)
[Reference](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/bluetooth/index.html)
[Reference](https://www.arduino.cc/reference/en/libraries/bluetoothserial/)
[Reference](https://github.com/hen1227/bluetooth-serial)

# Creating a serial communication


## Download System.IO.Ports.nupkg

We will be using [System.IO.Ports](https://www.nuget.org/packages/System.IO.Ports) DLL to make the serial communication work. Find **Download package** and download the package. 

## Extracting .nupkg
Notice that the extension is called *.nupkg*, its another way being compressed like *.zip*. One way to extract the folder is to use the [7zip](https://www.7-zip.org/download.html) or change the extension file to **.zip** (can not guarantee you this will work on every device, just an FYI). 

## Finding the correct System.IO.Ports DLL
When you open the folder, it should look like this:
<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/97ad508d-9166-4e2d-873e-7941e0e3fced">
</p>




Click *lib* and select *netStandard2.0*:
<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/c485535a-e443-4321-b316-2dd2b6607056">
</p>





Where we want the DLL file only:
<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/f0a99645-6ddb-47b8-a0f2-7b0d0278ef0f">
</p>


## Add the DLL to the Unity Project
We will be focusing in the bottom section of Unity:

<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/6a3a313d-bb65-4575-a36b-f90b8f1a1d4e">
</p>


On the left tab, right click on the **Assets** folder and create a new folder where we will name it **Plugins**:

<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/923bc413-3bbd-4c90-9033-05cff5fee25d">
</p>

Now copy the DLL file into the *Plugins* folder. Where you should have the following:

<p align="center">
  <img width="460" height="300" src="https://github.com/artorias961/Smart-Program-VR-AR-XR-Tech-for-Virtual-Learning-Space-Summer-2024/assets/54751574/26fd4689-ef27-4299-9463-79b0f6c7a15c">
</p>


## Write the Unity Script for Serial Communication
Go to the **Assets** folder and create a *C# Script*. Double click the file and add the following code:
```c#
using System.IO.Ports;
using UnityEngine;

public class SerialCommunication : MonoBehaviour
{
    private SerialPort serialPort;

    void Start()
    {
        // This runs once when the script is loaded
        // Replace "COM3" with your actual COM port <-------------- VERY IMPORTANT
        serialPort = new SerialPort("COM4", 115200);
        serialPort.Open();
        Debug.Log("Serial port opened.");
    }

    void Update()
    {
        // This runs once per frame
        if (serialPort.IsOpen)
        {
            try
            {
                // Check if there's incoming data
                if (serialPort.BytesToRead > 0)
                {
                    string incomingData = serialPort.ReadLine();
                    Debug.Log("Received from ESP32: " + incomingData);
                }

                // Send data to ESP32 if the space key is pressed
                if (Input.GetKeyDown(KeyCode.Space))
                {
                    serialPort.WriteLine("Hello from Unity!");
                    Debug.Log("Sent to ESP32: Hello from Unity!");
                }
            }
            catch (System.Exception e)
            {
                Debug.LogWarning("Serial communication error: " + e.Message);
            }
        }
    }

    void OnApplicationQuit()
    {
        // This runs once when the application is quitting
        if (serialPort != null && serialPort.IsOpen)
        {
            serialPort.Close();
            Debug.Log("Serial port closed.");
        }
    }
}
```


## Arduino Code:

```arduino


#define LED_PIN 13
// Creating a variable for increment
int counter = 0;

// Setup function runs once when the ESP32 starts
void setup() {
  // Initialize hardware serial communication at 115200 baud rate
  Serial.begin(115200);
   while (!Serial) {
    ; // Wait for serial port to connect
  }
  
  // Print a message to the serial monitor
  Serial.println("ESP32 is ready to communicate with Unity");

  // Initialize the LED pin as an output
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  // Check if data is available on the hardware serial
  if (Serial.available()) {
    // Read the incoming serial data
    String message = Serial.readString();
    // Print the received message to the serial monitor
    Serial.println("Message from Unity: " + message);
  }
  
  // Write a test message to the serial monitor at regular intervals
  Serial.println("ESP32 is ready to communicate " + String(counter));
  counter++;

  // Turn the LED on
  digitalWrite(LED_PIN, HIGH);
  // Wait for half a second
  delay(500);
  // Turn the LED off
  digitalWrite(LED_PIN, LOW);
  // Wait for half a second
  delay(500);
}

```

