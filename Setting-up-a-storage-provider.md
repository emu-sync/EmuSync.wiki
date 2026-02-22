Before you can do anything in EmuSync, you need to connect to a storage provder. This is where EmuSync will store your game saves, as well as using it as a pseudo database. Once you have set up a storage provider, you can set up your first [[game sync | Setting up a game sync]].

## Setting up a provider

1. Go to `This device`.
1. In the `Storage provider` section, select one of the available storage providers.

### Google Drive
1. A window should pop up, prompting you to log in or select an account.  
   <img width="400" height="413" alt="image" src="https://github.com/user-attachments/assets/435cb4bf-569f-4bbe-8bac-aa0eda452a9f" />
1. Log in or select the account you wish to use.
   - You may be prompted to complete a 2FA check if you have it set up on your account.
1. You will then be asked to grant EmuSync permission to your Drive. EmuSync will only ever request access to the files and folders it creates - it won't have access to the other files in your device.  
   <img width="400" height="379" alt="image" src="https://github.com/user-attachments/assets/5e62d916-6e0b-461e-a6fa-1fe4f09ed0f6" />
1. Click the `Allow` button.
1. If the link was successful, you should see a message: `Auth successful - please close this window`.
1. Close the window - you should now see your linked storage provider.  
   <img width="400" height="332" alt="image" src="https://github.com/user-attachments/assets/ba97b4c2-8c2e-493a-acfd-43750efed091" />


### Dropbox
1. A window should pop up, prompting you to log in.
1. After logging in, you may see a screen like this:  
   <img width="400" height="360" alt="image" src="https://github.com/user-attachments/assets/e8891d98-b9ce-4288-a981-24834e24efb7" />
1. Click the `Continue` button.
1. Log in or select the account you wish to use.
   - You may be prompted to complete a 2FA check if you have it set up on your account.
1. You will then be asked to grant EmuSync permission to your Dropbox. EmuSync will only ever have access to the files and folders it creates - it won't have access to the other files in your device.
   - <img width="400" height="292" alt="image" src="https://github.com/user-attachments/assets/4399f54c-6c32-4fd5-a78b-6bda84dea953" />
1. Click the `Allow` button.
1. If the link was successful, you should see a message: `Auth successful - please close this window`.
1. Close the window - you should now see your linked storage provider.  
   <img width="400" height="323" alt="image" src="https://github.com/user-attachments/assets/33921871-25d9-42cc-9f3a-99a9042687b0" />

### Shared/local folder
1. A popup should appear where you can enter the desired folder path.
   - If you are on Windows using a shared folder, you need to specify the full path rather than the letter it might be mapped to. For example, if you have a shared folder mapped to `X:` on your device, instead of `X:\MySharedFolder` it should be `\\YourDevice\MySharedFolder`.
   - If you are on Windows, you can enter the username and password required to access the folder (if required).
   - If you are on Linux, you will need to ensure the folder is mounted and accessible to your user outside of EmuSync.
2. Click the `Save` button to save the details. If this fails, double check you have entered the correct username/password and the correct path.