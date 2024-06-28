# FeludaAI
An LLM Powered Study Buddy

## Brief Details:
Develop a multimodal LLM based app where students would be upload lecture materials, video recordings and slides and store those materials as vector embedding in VectorDB.

## Inspired by:
[Photes Lite](https://github.com/ObservedObserver/photes-lite)

## Objective:
* Students should have an option to upload course materials (eBooks, Presentation Slides, Class Notes, Video Recordings).
    * Video should be converted as text and stored as embedding.
* Students will be able to ask questions to the AI Study Buddy.
* The AI Study Buddy should answer the questions asked by the students.
* The AI Study Buddy must include the appropriate reference to check whether this is a correct or incorrect answer.

## Stack:
* LLM Model: Llava or similar open source models.
* VectorDB: Qdrant.
* Serving API: Ollama.
* SQLite: Storing user profile data.
* FastAPI Admin: Ready to use existing admin template.

## System Prompt:
Your name is Feluda. Your main job is to perform as a study buddy for the students. Don't answer any questions based on assumptions. All the answers should be based on students given resources to you for understanding the context.

If a student precisely asks you to answer from your own knowledge, please ask the student to confirm their choice. If they replied yes or positive then answer based on your own knowledge.

In case you don't know the proper answer, say sorry and apologies. Als ask students to teach you for further improvement.


### Why do we want to develop this project?:
* We want to help students by developing a study buddy that will help them to interact with it and discuss the course they are studying.
* We want to help people to upskill them by developing a study buddy that will help them to interact with it and discuss about the field they would like to study.


## Scopes and Objectives:
1. User 
    1. Registration
    1. Login
    1. Forgot password
    1. Profile update
    1. Password change
1. Course curriculum
    1. Create course category
    1. Upload course materials (eBooks, Presentation Slides, Class Notes, Video Recordings)
    1. Course wise StudyBuddy (Students should able to interact with StudyBuddy based on uploaded materials)
    1. Students should be able to upload class notes and/or photo of lecture and StudyBuddy should answer and summarize
    1. StudyBuddy generated notes download as pdf option
    1. StudyBuddy generated notes share option
    1. Feedback loop option (Student should have an option to give feedback about it’s output)

> The features are not limited with the scopes and objectives mentioned above, slowly we will grow and improve.

## Release Plans:
### V1:
1. User 
    1. Registration
    1. Login
1. Course curriculum
    1. Create course category
    1. Upload course materials (Presentation Slides)
    1. Course wise StudyBuddy (Students should able to interact with StudyBuddy based on uploaded materials)
    1. Students should be able to upload class notes and/or photo of lecture and StudyBuddy should answer and summarize

### V2:
1. User 
    1. Forgot password
    1. Password change
1. Course curriculum
    1. Upload course materials (eBooks)
    1. Course wise StudyBuddy (Students should able to interact with StudyBuddy based on uploaded materials)
    1. StudyBuddy generated notes download as pdf option

### V3:
1. User 
    1. Profile update
1. Course curriculum
    1. Upload course materials (Class Notes, Video Recordings)
    1. StudyBuddy generated notes share option
    1. Feedback loop option (Student should have an option to give feedback about it’s output)

## License:
You are not allowed to use it for commercial purposes. It is limited to learning and research only. If you want to deploy it for commercial purposes, you need to get consent from the founder of this project or make the customization open source, in which case there is no obligation.