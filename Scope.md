
<img width="301" height="281" alt="image" src="https://github.com/user-attachments/assets/c37be450-c9d4-4a8f-8f51-65206bfec6ec" />


## Goal

Support English learners by providing simplified, level appropriate audio conten, helping them focus on listening practice.

## Overall Flow

Original audio/video → Original transcript → Simplified transcript → Simplified audio

## Functionalities

**Cross-platform**

- A web app accessible across mutiple platforrms (desktop, tablet, mobile)

**API Key configuration**

- Provide a clear instruction/guide for users without API keys

**Input priority**

- Audio is primary input, text is supplementary

**File upload support**

- Upload options: Audio and video
- Supported formats:
    - mp3, mp4, AVI...
    - streaming services (Low priority)

**Language Level** 

- Users can set English proficiency level
    - Beginner (~500 wf))
    - Elementary (~1000 wf)
    - Lower-intermediate (~2000 wf)
    - Intermediate (~3000 wf)
    - Higher-intermediate (~4000 wf)
- Maintain persistent predefined lists (e.g., word lists/idioms) as files
    - Can be updated by researchers/developers periodically

## User Interface

- Proficiency Level Setting
- Button to upload audio/video
- Button to play simplified audio
- Support simplified transcript display
- Additional screen to review:
    - Original audio(video? maybe)
    - Original transcript

## **Technology & Reference**

- Speech-to-text models:
    - OpenAI GPT-4o Transcribe, Whisper
    - Google Cloud Speech-to-Text
- Reference product:
    - Fluentsea - for UX and feature inspiration

## Version Control & Sharing

Use Github to version control source code

