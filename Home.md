Welcome to the Audio_Transcript_fro# Goal: I this will describe Azure Speech to text using Speech_service API so origin audio file is recorded in English language

## Using the Azure AI Speech SDK

![image](https://github.com/user-attachments/assets/bfe5382c-a958-493e-9510-ee071d7bb267)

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


# Note:  
## Azure Speech-to-Text supports multiple formats, but for best accuracy and performance, you should follow these conditions:

### ✅ Recommended Audio Format for Azure Speech-to-Text
For best transcription quality, your audio file should be:

* Format: .wav (PCM or RIFF)
* Bitrate: 16-bit
* Sampling Rate: 16 kHz or 8 kHz (higher is better)
* Channels: Mono (1 channel)
* Encoding: PCM (Pulse Code Modulation) or WAV

###  ✅ Other Supported Formats
Azure also supports these formats:

* MP3
* M4A
* FLAC
* OGG
* AMR
* Opus
However, these formats might need conversion before transcription for best results.

###  ❌ Avoid These Issues
* Stereo (2 channels) files → Azure might fail or drop one channel.
* Low-quality audio (below 8 kHz) → Leads to poor transcription accuracy.
* Compressed audio (MP3, AAC, etc.) → Less accurate than PCM/WAV.

###  File type/extention used is .WAV
![image](https://github.com/user-attachments/assets/dfc9d26e-b7bd-4fae-9b64-e4e7fdf0c3ef)

###  File type used is Mono Channel
![image](https://github.com/user-attachments/assets/5b6f23d2-44ac-4842-b789-e9495da1e935)


