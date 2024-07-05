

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
    // Declare a SerialPort object to manage the serial communication
    private SerialPort serialPort;

    void Start()
    {
        // Initialize the SerialPort object with the specified COM port and baud rate
        // Replace "COM3" with your actual COM port
        serialPort = new SerialPort("COM3", 115200);
        
        // Open the serial port for communication
        serialPort.Open();
        
        // Log a message indicating that the serial port is open
        Debug.Log("Serial port opened.");
    }

    void Update()
    {
        // Check if the serial port is open before attempting to read or write
        if (serialPort.IsOpen)
        {
            try
            {
                // Read incoming data from the serial port until a newline character is encountered
                string incomingData = serialPort.ReadLine();
                
                // Log the received data for debugging purposes
                Debug.Log("Received from ESP32: " + incomingData);

                // Check if the space key is pressed to send data to the ESP32
                if (Input.GetKeyDown(KeyCode.Space))
                {
                    // Write a message to the serial port
                    serialPort.WriteLine("Hello from Unity!");
                    
                    // Log a message indicating that data has been sent to the ESP32
                    Debug.Log("Sent to ESP32: Hello from Unity!");
                }
            }
            // Catch any exceptions that occur during serial communication
            catch (System.Exception e)
            {
                // Log a warning message if an error occurs
                Debug.LogWarning("Serial communication error: " + e.Message);
            }
        }
    }

    void OnApplicationQuit()
    {
        // Close the serial port if it is open when the application is quitting
        if (serialPort != null && serialPort.IsOpen)
        {
            serialPort.Close();
            
            // Log a message indicating that the serial port has been closed
            Debug.Log("Serial port closed.");
        }
    }
}

```


