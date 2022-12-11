## TL;DR

- Create a [Reddit](https://reddit.com) account and create your first [app](https://www.reddit.com/prefs/apps/).
- Copy the **clientid** and **secret key** and paste it to **config.json** (Located in `/RedditC2/Teamserver/`)
- You are ready to go!

## Creating your Reddit bot  

- Once you have created (or already have) an account, go to [apps](https://www.reddit.com/prefs/apps/).  
- Click on **create app** button, located in the bottom of the page.
- Fill in the details like below (Note: Change the name to something unique)
![image](https://user-images.githubusercontent.com/37262788/206731199-dd554c60-27bc-4601-983f-637a3d0760fc.png)
- Click **create app** and copy the **client_id** and **secret** keys.

## Configure the Teamserver
- Go to the Teamserver's folder and open a file named **config.json**
- Paste the **client_id** and **secret** keys, which you got from the previous steps, and save the file.
- The final output should look something like this:  
![image](https://user-images.githubusercontent.com/37262788/206731926-fdcdaaea-e7e0-4cb1-99a2-ae767b4b4d4f.png)

Congratulations, the TeamServer setup is finished, now start the teamserver by executing the following command:  
```
python3 teamserver.py
```