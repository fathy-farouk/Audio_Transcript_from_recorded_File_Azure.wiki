Welcome to the Audio_Transcript_fro# Goal: I this will describe Azure Speech to text using Speech_service API so origin audio file is recorded in English language

## Using the Azure AI Speech SDK

![image](https://github.com/user-attachments/assets/4abb8a09-a4d4-4a7e-80e1-4243ecb2e2bb)

1. Use a SpeechConfig object to encapsulate the information required to connect to your Azure AI Speech resource. Specifically, **its location and key**.
2. Optionally, use an **AudioConfig** to define the input source for the audio to be transcribed. By default, this is the default system microphone, but you can also specify an audio file.
3. Use the **SpeechConfig** and **AudioConfig** to create a **SpeechRecognizer** object. This object is a proxy client for the Speech to text API.
4. Use the methods of the **SpeechRecognizer** object to call the underlying API functions. For example, the **RecognizeOnceAsync()** method uses the Azure AI Speech service to asynchronously transcribe a single spoken utterance.
5. Process the response from the Azure AI Speech service. In the case of the **RecognizeOnceAsync()** method, the result is a SpeechRecognitionResult object that includes the following properties:
* _Duration_
* _OffsetInTicks_
* _Properties_
* _Reason_
* _ResultId_
* _Text_

Output sample:

![image](https://github.com/user-attachments/assets/3fc42e0f-405d-47a4-9f46-98abeede03ca)


# Note: for importing recording file:
## File type/extention must be .WAV
![image](https://github.com/user-attachments/assets/dfc9d26e-b7bd-4fae-9b64-e4e7fdf0c3ef)

## File must be Mono Channel
![image](https://github.com/user-attachments/assets/5b6f23d2-44ac-4842-b789-e9495da1e935)


