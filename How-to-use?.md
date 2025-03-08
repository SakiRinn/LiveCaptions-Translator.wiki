This tool is based on Windows LiveCaptions, which is available in Windows 11, version 22H2 and later.

We suggest you have .NET runtime 8.0 or higher installed. If you are not available to install one, you can download the `with runtime` version but its size is bigger.

## Turn on live captions

You need to follow [Microsoft's instructions](https://support.microsoft.com/en-us/windows/use-live-captions-to-better-understand-audio-b52da59c-14b8-4031-aeeb-f6a47e6055df) to enable vanilla Live captions application.

Most importantly, select **Position** > **Overlaid on screen** in Windows LiveCaption settings. Otherwise, you may encounter display glitches, such as unwanted margins appearing at the top or bottom of the screen.

**Remember:** Install all your language needed to save time.

## Main Page

Main Page gives its main functions, get the text from vanilla LiveCaptions and the translated result. It will use Google Translate v1 by default.

![image](https://github.com/user-attachments/assets/b6fd1dda-e538-4532-aecd-316ec93cba0e)

① will give you the ability to  display previous max 6 captions.

② will stop the translate function but log to database only.

③ will open an external window, allowing your subtitles to be transparently overlaid onto the screen.

![40a402da-7370-438f-bd4f-e7e4cda13848](https://github.com/user-attachments/assets/e6be084b-7fcc-4321-b33d-374601c9c3df)


## Setting Page

Setting Page shows the content you can config. It might be the translate frequency or the API you want to choose.

Certain settings, such as *source language* and *microphone audio inclusion*, must be configured within Windows LiveCaptions. Therefore, we've provided a button for your convenience to quickly open Windows LiveCaptions.

In case you don't know, the target language is editable.

**Note:** Please click "Hide" to hide Windows LiveCaptions instead of closing it directly.

![image](https://github.com/user-attachments/assets/4d92a0a2-3a05-425f-87d1-a8c1a8285b38)

## Prompt Page

Prompt Page allows you to set the prompt config for LLM. We have already given one for you to use.

**Note:** The `{0}` in the prompt indicates the target language, so please make sure that your prompt has `{0}`.

![image](https://github.com/user-attachments/assets/31c74841-86da-4dbd-8ebc-f4dd50edecdf)

## History Page

History Page shows all the content written to database. You can choose search, export to csv or clear them. You can also use Navicat or DataGrip to access databse file.

![image](https://github.com/user-attachments/assets/569b90a7-0913-4d30-8499-1199f3fa1b61)