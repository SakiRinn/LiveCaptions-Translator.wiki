This page tries to solve some common issues.

## Windows Defender tells me it's a virus!

Except the first version, GitHub Action auto CI compiles all the builds. All the codes are opensource in this repo.

Besides, we currently don't have money or motivation to buy a certification to sign this. So, if you still don't trust this you can compile your own build.

## I lost my LiveCaptions window!

This is a known issue in early version and should be solved by now. You can click setting page's button to call it back.
![image](https://github.com/user-attachments/assets/b8d3e85c-6ad6-41b7-9895-80c2f686e410)

## HTTP Error - unauthorized

Checked the api you used, specifically, the api key part.

## [Translation Failed] The request was canceled due to the configured HttpClient.Timeout of 5 seconds elapsing.

The speed of you api call back is slower than 5 second. In this case we suggest you use a faster api, or just free Google translate instead.

## [Translation Failed] No connection could be made because the target machine actively refused it.

It might have varieties like `[Translation Failed]Object reference not set to an instance of an object.` or `Not Found`.

Deal it as 404 error. I suggest use curl or postman to test this.

![image](https://github.com/user-attachments/assets/3182c790-3c57-49db-8dae-4fc5768272f1)

More specifically, the endpoint you use did not give a valid output, or even no response at all.

- Check your endpoint if it really exists. You can use 
```bash
telnet {{domain}} {{port}}
```
to test.

- Check your URI route if it is valid.

According to OpenAI [docs](https://platform.openai.com/docs/api-reference/making-requests), your route should look like in this way:

![Image](https://github.com/user-attachments/assets/570be27e-ae7d-4cbe-9177-d2de9ced7722)

If you directly write a root of you api domain it might not work.


## I need xx function.

[But...](https://github.com/SakiRinn/LiveCaptions-Translator/wiki/I-need-xx-function.-Why-don't-you-provide%3F)