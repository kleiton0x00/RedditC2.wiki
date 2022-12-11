I have developed the agents in both Python and C# language. Both do the same task, however the python's version is much faster compared to the C# one.

## Compatibility

The **python** version works on both **Linux** and **Windows**, whereas the **C#** version works only in **Windows** (since it is compiled in exe format).

## Setup the Python agent

Setting up the python agent is very easy, you only need to change the values on line 62-68 with the credentials you generated from the [previous steps](https://github.com/kleiton0x00/RedditC2/wiki/Teamserver-Setup):
- client_id
- secret
- reddit username
- reddit password
- subreddit (the same as the teamserver's)
- listener_id (the same as the teamserver's)

## Setup the C# agent

In this version, you only need to change the values on line 20-23 with the credentials you generated from the [previous steps](https://github.com/kleiton0x00/RedditC2/wiki/Teamserver-Setup):  
- reddit username
- reddit password
- subreddit (the same as the teamserver's)
- listener_id (the same as the teamserver's)

When compiling the C# agent (you will need Visual Studio installed), it is necessary to have installed the required Libraries: `RedditSharp`. In order to do so, please follow the next steps:

1. Click on **Project** tab and click on **Manage NuGet Packages...**  
![install_vs_library](https://user-images.githubusercontent.com/37262788/206898665-80dba22f-f380-4075-b950-4602e77548a9.jpg)  

2. Click on **Browse** and search for **RedditSharp**. Install the version **1.1.13**:  
![Screenshot from 2022-12-11 11-29-32](https://user-images.githubusercontent.com/37262788/206898734-d32d5f9e-56a3-4534-935e-4f10a521d433.png)  

If any error happens, feel free to open a new [issue](https://github.com/kleiton0x00/RedditC2/issues).

