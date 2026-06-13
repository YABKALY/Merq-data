# Merq Data

**Merq Data** is an open-source AI dataset collection platform designed to help communities, researchers, developers, universities, and organizations collect, review, manage, and export high-quality Ethiopian datasets for machine learning and artificial intelligence research.

The platform focuses on solving one of the biggest challenges in AI development: the lack of clean, local, diverse, and well-structured datasets. Many AI systems are trained using data from other countries, cultures, and languages, which makes them less accurate and less useful for Ethiopian contexts. Merq Data aims to support the creation of datasets that represent Ethiopian languages, communities, environments, and real-world use cases.

The first version of Merq Data focuses on collecting Amharic text-based speech data. Admins can upload Amharic text prompts, and volunteers can register through a mobile application, view assigned text, record themselves reading the text, and submit the audio recording. Each submission is stored with useful metadata such as age range, sex, native language, region, and submission status. Admins or reviewers can then listen to the recordings, approve or reject them, and export approved data as an AI-ready dataset.

## Project Goal

The main goal of Merq Data is to make Ethiopian AI dataset collection easier, more organized, ethical, and open-source.

Merq Data is built to support:

* Local language AI research
* Speech recognition dataset collection
* Text-to-speech dataset preparation
* Natural language processing projects
* Academic research
* Community-based data collection
* Open-source AI development
* Dataset review and quality control
* Structured dataset export for machine learning

## Why Merq Data?

AI systems need data to learn. However, high-quality Ethiopian datasets are still limited, especially for local languages such as Amharic, Afan Oromo, Tigrinya, Somali, Sidama, Wolaytta, and others.

Without strong local datasets, it becomes difficult to build accurate AI tools for:

* Speech-to-text systems
* Text-to-speech systems
* Translation tools
* Chatbots
* Voice assistants
* Local language search engines
* Educational AI tools
* Accessibility tools
* Public service automation
* Research and innovation

Merq Data helps solve this problem by providing a platform where data can be collected from real volunteers, reviewed by admins or experts, and exported in a structured format for AI training.

## How the Platform Works

The basic workflow of Merq Data is simple:

1. Admin creates a dataset project.
2. Admin uploads text prompts.
3. Volunteers register on the mobile app.
4. Volunteers provide profile information such as age range, sex, native language, and region.
5. Volunteers receive assigned text prompts.
6. Volunteers read the text and record audio using their phone.
7. The audio recording is uploaded to the backend.
8. Reviewers or admins check the quality of the recording.
9. Approved recordings become part of the final dataset.
10. Admin exports the dataset for machine learning or research use.

## Main Users

### Admin

The admin manages the platform and controls dataset collection activities.

Admin responsibilities include:

* Creating dataset projects
* Uploading text prompts
* Managing volunteers
* Reviewing submitted recordings
* Approving or rejecting submissions
* Monitoring dataset progress
* Exporting approved datasets

### Volunteer

Volunteers are users who contribute data through the mobile app.

Volunteer activities include:

* Registering an account
* Providing demographic information
* Accepting consent agreement
* Viewing assigned text prompts
* Recording audio
* Previewing recordings
* Submitting recordings
* Tracking submission status

### Reviewer

Reviewers check the quality of submitted data before it becomes part of the final dataset.

Reviewer activities include:

* Listening to submitted recordings
* Checking if the audio matches the text
* Checking clarity and noise level
* Approving valid recordings
* Rejecting poor-quality recordings
* Adding review comments

## Key Features

### Admin Dashboard

The admin dashboard allows platform managers to control the dataset collection process.

Planned admin features include:

* Admin authentication
* Dataset project management
* Text prompt upload
* Volunteer management
* Submission review
* Audio playback
* Approval and rejection workflow
* Dataset progress tracking
* Dataset export

### Mobile App for Volunteers

The mobile app allows volunteers to participate in dataset collection easily.

Planned mobile features include:

* Volunteer registration
* Login and authentication
* Profile setup
* Consent agreement
* View assigned text
* Record audio
* Play recording before submission
* Submit recording
* View completed tasks
* Offline-first recording support in future versions

### Dataset Review System

Merq Data includes a review process to improve dataset quality.

Each recording can have one of the following statuses:

* Pending
* Approved
* Rejected
* Needs correction

This helps ensure that only useful and high-quality data is included in the final exported dataset.

### Dataset Export

Approved data can be exported in structured formats for AI and machine learning use.

Possible export formats include:

* CSV
* JSON
* ZIP with audio files
* Metadata file with speaker information
* AI-ready dataset folder structure

Example dataset output:

```text
dataset/
├── audio/
│   ├── recording_001.wav
│   ├── recording_002.wav
│   └── recording_003.wav
├── metadata.csv
└── dataset-info.json
```

Example metadata fields:

```text
recording_id
text_prompt
audio_file
age_range
sex
native_language
region
status
created_at
```

## First Version Focus

The first version of Merq Data focuses on Amharic speech dataset collection.

The MVP will include:

* Admin login
* Text prompt upload
* Volunteer registration
* Volunteer profile setup
* Audio recording from mobile app
* Audio submission
* Admin review
* Approve/reject workflow
* Dataset export

After the first version, the platform can expand to support more Ethiopian languages and more data types.

## Future Expansion

Merq Data is designed to grow beyond speech data collection.

Future versions may support:

* Multiple Ethiopian languages
* Image dataset collection
* Text dataset collection
* Video dataset collection
* Translation dataset collection
* OCR dataset collection
* Field data collection with GPS
* Offline data collection
* Dataset quality scoring
* Automatic audio validation
* Noise detection
* Duplicate submission detection
* Role-based access control
* Public dataset publishing
* Researcher dashboard
* API access for datasets

## Ethical Data Collection

Because Merq Data collects human-generated data, ethical data collection is very important.

The platform should include:

* Clear consent agreement
* Transparent explanation of data usage
* Privacy-aware metadata collection
* Age range instead of exact date of birth
* Option to avoid collecting unnecessary personal information
* Secure storage of submitted data
* Review process before dataset export

Volunteers should understand that their submitted recordings may be used for AI research, machine learning model training, and open-source dataset development.

## Example Use Case

An admin wants to build an Amharic speech dataset.

The admin uploads 1,000 Amharic sentences. Volunteers register on the mobile app and fill in their basic profile information. Each volunteer receives a sentence, reads it aloud, records their voice, and submits the audio. Reviewers listen to each recording and approve the good ones. Finally, the admin exports the approved recordings and metadata as a complete dataset.

This dataset can then be used to train or test Amharic speech recognition models.

## Technology Stack

The planned technology stack for Merq Data is:

* **Mobile App:** flutter
* **Admin Dashboard:** React Type script
* **Backend:** Go
* **Database:** PostgreSQL
* **File Storage:** Supabase Storage, S3, or compatible storage
* **Authentication:** JWT-based authentication
* **API Documentation:** Swagger / OpenAPI
* **Version Control:** Git and GitHub

##

## Open Source Contribution

Merq Data is an open-source project. Contributors are welcome to help improve the platform.

Contributors can help with:

* Mobile app development
* Backend API development
* Admin dashboard development
* UI/UX design
* Database design
* Documentation
* Testing
* Dataset export formats
* Security improvements
* Language support
* Code review

## Vision

The vision of Merq Data is to become a trusted open-source platform for building Ethiopian AI datasets.

By helping communities collect and organize local data, Merq Data can support the development of AI systems that understand Ethiopian languages, culture, and real-world needs.

Merq Data exists to make local AI development more accessible, inclusive, and data-driven.
