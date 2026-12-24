# TokenDeck

See which AI models fit your computer; chat with them; run teams of agents or simply experiment.
Download models directly and chat.
(Image models supported)

Everything runs on your own PC.




## Download
Get the Windows installer from the [latest release](https://github.com/sharpshooterdev/tokendeck/releases/latest). It is the file ending in `-setup.exe`.

### Why does Windows show a blue warning?
TokenDeck isn't code-signed yet, so Windows doesn't recognize who made it and may show "Windows protected your PC". Only download TokenDeck from this page.

To check that you have the real file, open PowerShell in your download folder and run:

```powershell
Get-FileHash .\tokendeck-0.4.1-windows-x86_64-setup.exe
```

For version 0.4.1 the result should be:

```
F341D2C442014E5BFF1ECBE7E790E2D3927C8A629323A5C8692F66EEAF28C6D7
```

If it's different, don't run the file. If you'd rather not install an unsigned app, that's fine too.

## What you need
- Windows on a 64-bit PC... macOS and Linux support coming soon.
- [Ollama](https://ollama.com), [LM Studio](https://lmstudio.ai) or [llama.cpp](https://github.com/ggml-org/llama.cpp) to run the models

## Privacy
There is no account. Chats are saved on your computer and go to the model server you choose.

Speed test results stay on your computer unless you choose to share them. Shared results are public and list your hardware, system version, the model, its speed and memory use. You can remove them again.

TokenDeck counts how many copies are open. While it is open, it sends a random number, new at every start, and the app's version every five minutes. Nothing about you or your computer is sent, and internet addresses are not saved. You can turn this off in settings.

The community chat is public, and the app connects to it only while you have it open. Messages and nicknames are deleted after 24 hours. To stop spam, a scrambled code made from your internet address is kept with each message, report or block for 24 hours. The address itself is not saved.

The app also goes online to load model lists and scores from Hugging Face and Epoch AI, to download models you pick, and to check this page for updates.

## Agent tools
Agent tools are off until you turn them on. They can run commands and change files on your PC. Keep them on "ask" to approve each action first. "Auto" will exacute without human input.

## Updates
TokenDeck checks for a new version when it opens and asks before installing it.

##
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/7c6d35d8-4a30-47df-9b17-4fc0bcc293bc" />

##
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/68024187-d73d-4424-89a5-c3d921e82d74" />

##
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/e36e5e7f-1ab4-4824-9f1d-d7e9eaadd589" />

##
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/c61c869a-cefa-4ce9-9b8f-794205e6b9fb" />
