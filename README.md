# Clear View – See Through the Ad
### An AI-Powered Media Literacy and Health Awareness Platform

**Clear View** is an interactive media literacy and health awareness platform designed to help students understand how advertisements influence their decisions, recognise hidden persuasion techniques, and make informed choices about products such as pan masala, areca nut products, and smokeless tobacco.

The project combines **Artificial Intelligence, image analysis, Optical Character Recognition (OCR), interactive learning, and health awareness** to help students look beyond attractive advertisements and understand the messages they communicate.

> **A famous face is not a safety label.**

---

## Table of Contents

- [1. About the Project](#1-about-the-project)
- [2. Problem Statement](#2-problem-statement)
- [3. Project Objectives](#3-project-objectives)
- [4. Key Features](#4-key-features)
- [5. How the System Works](#5-how-the-system-works)
- [6. System Architecture](#6-system-architecture)
- [7. Technologies Used](#7-technologies-used)
- [8. AI Advertisement Scanner](#8-ai-advertisement-scanner)
- [9. AI Chat Assistant – Clear](#9-ai-chat-assistant--clear)
- [10. Interactive Learning Modules](#10-interactive-learning-modules)
- [11. Project Installation](#11-project-installation)
- [12. Backend Configuration](#12-backend-configuration)
- [13. Deployment](#13-deployment)
- [14. Security and Privacy](#14-security-and-privacy)
- [15. Educational Impact](#15-educational-impact)
- [16. Future Scope](#16-future-scope)
- [17. Limitations](#17-limitations)
- [18. Disclaimer](#18-disclaimer)
- [19. License](#19-license)

---

## 1. About the Project

Clear View is a student-focused digital awareness platform that explores the relationship between advertising, celebrity influence, consumer behaviour, and public health.

Many advertisements use celebrities, attractive visuals, emotional music, lifestyle imagery, and carefully selected slogans to create positive associations with products.

These techniques can influence young audiences even when the advertisement does not provide meaningful information about the product's ingredients or health effects.

Clear View addresses this problem through an interactive educational experience.

Students can:

- Explore how advertisements influence people's thinking.
- Identify common advertising and persuasion techniques.
- Upload advertisement images for AI-assisted analysis.
- Understand potentially misleading claims and hidden disclaimers.
- Learn about the health risks associated with areca nut and smokeless tobacco.
- Interact with an AI-powered educational chatbot.
- Test their knowledge through an interactive quiz.
- Make a personal commitment through the Clear View pledge.

**Target Audience:** Students aged approximately 12–18 years.

**Primary Focus:** Media literacy, responsible decision-making, advertising awareness, and health education.

---

## 2. Problem Statement

Young people are frequently exposed to advertisements through television, social media, websites, and other digital platforms.

Some advertisements promote products using:

- Celebrity endorsements.
- Attractive packaging and branding.
- Friendship and social acceptance.
- Emotional storytelling.
- Lifestyle associations.
- Alternative product branding and surrogate advertising.
- Small or less noticeable product warnings.

As a result, students may associate a popular personality, attractive advertisement, or familiar brand with product safety and social acceptance.

However, popularity and advertising appeal do not establish that a product is safe.

There is a need for an engaging educational platform that helps students critically analyse advertisements, identify persuasion techniques, and access reliable health information.

**Clear View aims to address this challenge through AI-assisted advertisement analysis and interactive digital learning.**

---

## 3. Project Objectives

1. Develop media literacy among school students.
2. Create awareness about advertising and celebrity influence.
3. Help students identify hidden persuasion techniques.
4. Use AI to analyse uploaded advertisement images.
5. Apply OCR technology to extract visible text from advertisements.
6. Explain the potential health risks associated with areca nut and smokeless tobacco products.
7. Provide an AI-powered chatbot for educational questions.
8. Encourage critical thinking and responsible decision-making.
9. Promote awareness about peer pressure and refusal skills.
10. Make health education interactive and accessible through a web-based platform.

---

## 4. Key Features

### 4.1 Interactive Advertisement Decoder

Students can interact with a fictional advertisement and select different highlighted elements to understand the persuasion techniques behind them.

The demonstration includes:

- Celebrity endorsement.
- Aspirational slogans.
- Social belonging and friendship.
- Small-print product disclaimers.

Each selection explains the psychological message behind the advertisement and provides a question that encourages critical thinking.

### 4.2 Six Advertising Techniques

The platform introduces six common advertising techniques:

| Technique | Description |
|---|---|
| Celebrity Halo | Transferring admiration for a celebrity to a product. |
| Lifestyle Association | Connecting a product with friendship, success, or enjoyment. |
| Surrogate Advertising | Promoting a familiar brand through another product or category. |
| Bandwagon | Creating the impression that everyone is using a product. |
| Emotional Music and Visuals | Using music, colours, and imagery to influence emotions. |
| Buried Disclaimers | Making important warnings difficult to notice or read. |

### 4.3 Health Awareness Section

Provides educational information about the health risks associated with areca nut and smokeless tobacco products.

Topics include:

- Oral cancer risk.
- Oral submucous fibrosis.
- Nicotine addiction.
- Early warning signs of oral health problems.
- Misleading product descriptions such as mouth freshener.
- Seeking professional help to quit tobacco.

### 4.4 AI Advertisement Scanner

Students can upload an advertisement image and receive an AI-generated analysis of its visual elements, possible persuasion techniques, and claims that may need verification.

### 4.5 AI Chat Assistant – Clear

An AI-powered educational assistant that answers questions about advertising, persuasion techniques, health awareness, and peer pressure.

### 4.6 Interactive Media Literacy Quiz

A 15-question quiz that tests students' understanding of advertising techniques and health awareness.

Questions are shuffled when the quiz starts or restarts. Students receive immediate feedback and explanations after selecting an answer.

### 4.7 Clear View Pledge

An interactive commitment section that encourages students to:

- Question what an advertisement is really selling.
- Check information using reliable health sources.
- Share their learning with friends and siblings.
- Support classmates who choose to say no.

---

## 5. How the System Works

Clear View consists of a browser-based frontend and a Google Apps Script backend connected to Google's Gemini AI service.

### Advertisement Analysis Workflow

1. A student opens the Clear View website.
2. The student selects an advertisement image.
3. The browser displays an image preview.
4. The image is resized and converted into JPEG format.
5. Tesseract.js attempts to extract visible text using OCR.
6. The browser sends the image data and extracted text to the Apps Script backend.
7. The backend processes the request and communicates with the Gemini API.
8. Gemini analyses the advertisement and generates structured findings.
9. The backend returns the analysis to the browser.
10. Clear View displays the results in an organised visual report.

### Chatbot Workflow

1. A student enters a question in the Clear chatbot.
2. The frontend adds the message to the conversation history.
3. The latest conversation messages are sent to the Apps Script backend.
4. The backend processes the request using Gemini.
5. The AI-generated response is returned to the website.
6. The chatbot displays the response.

---

## 6. System Architecture

```text
                 STUDENT / USER
                       |
                       v
              CLEAR VIEW WEBSITE
                  HTML + CSS
                  JavaScript
                       |
          +------------+------------+
          |                         |
          v                         v
   AI AD SCANNER               AI CHATBOT
          |                         |
          v                         v
   Image Upload              User Question
          |                         |
          v                         v
   Image Processing          Chat History
          |
          v
   Tesseract.js OCR
          |
          +------------+
                       |
                       v
              GOOGLE APPS SCRIPT
                    BACKEND
                       |
                       v
                 GEMINI API
                       |
                       v
              AI RESPONSE / ANALYSIS
                       |
                       v
               STRUCTURED RESULTS
                       |
                       v
               CLEAR VIEW WEBSITE
```

### Main System Components

| Component | Responsibility |
|---|---|
| HTML | Website structure and content. |
| CSS | Layout, colours, responsive design, and themes. |
| JavaScript | Interactive features and frontend logic. |
| Tesseract.js | Extracting text from advertisement images. |
| Google Apps Script | Backend request processing and API communication. |
| Gemini API | AI-powered advertisement analysis and chatbot responses. |

---

## 7. Technologies Used

### Frontend

**HTML5**
- Website structure.
- Content sections.
- Image upload interface.
- Quiz and chatbot components.

**CSS3**
- Responsive layouts.
- Custom colour themes.
- Dark and light appearance.
- Interactive buttons and cards.
- Mobile-friendly interface.

**JavaScript**
- Interactive advertisement decoder.
- Quiz logic and question shuffling.
- Image preview and processing.
- OCR integration.
- Chatbot communication.
- Dynamic AI analysis results.
- Pledge interaction.

### AI and Backend

**Google Apps Script**
- Server-side request processing.
- Communication between the frontend and Gemini.
- Backend API integration.
- Server-side API key management.

**Google Gemini API**
- Advertisement analysis.
- Persuasion technique identification.
- Explanation of advertising elements.
- Educational chatbot responses.

### Image Processing

**Tesseract.js**
- Browser-based OCR.
- Extraction of visible advertisement text.
- Providing extracted text as additional context for AI analysis.

**Canvas API**
- Image resizing.
- JPEG conversion.
- Image data preparation before upload.

### External Libraries and Resources

- Google Fonts – Fraunces and Inter.
- Tesseract.js 5.1.1.
- Google Apps Script Web App.
- Google Gemini API.

---

## 8. AI Advertisement Scanner

The AI Advertisement Scanner is one of the main features of Clear View.

It allows students to upload an advertisement image and examine how the advertisement communicates its message.

### Scanner Process

**Step 1 – Upload**

The student selects an advertisement image in JPG, PNG, or WebP format.

**Step 2 – Image Preview**

The uploaded image is displayed before scanning.

**Step 3 – Image Processing**

The browser uses the Canvas API to resize the image to a maximum dimension of approximately 1280 pixels and convert it into JPEG format.

**Step 4 – OCR Extraction**

Tesseract.js attempts to extract text from the advertisement.

**Step 5 – AI Analysis**

The image data and extracted OCR text are sent to the backend for AI-assisted analysis.

**Step 6 – Results**

The website displays the generated analysis in separate sections.

### Analysis Categories

The scanner is designed to examine the following categories:

| Category | What It Examines |
|---|---|
| Celebrity Influence | Whether a celebrity or public figure is used to influence perception. |
| Emotional Manipulation | Whether emotions, lifestyle, or social situations are used to persuade. |
| Hidden Disclaimers | Whether important warnings are difficult to notice. |
| Misleading Claims | Whether claims need further verification. |
| Marketing Techniques | Whether common advertising techniques are being used. |

### Analysis Results

The scanner can present:

- Advertisement summary.
- Product category or type.
- Visual findings.
- Detected or possible persuasion techniques.
- Evidence from the advertisement.
- Explanation of each finding.
- Intensity indicators.
- Claims that need verification.
- Reference notes.
- Questions students should ask themselves.

### Finding Status

The interface supports the following finding statuses:

| Status | Meaning |
|---|---|
| Detected | The AI identified supporting evidence. |
| Possible | The technique may be present. |
| Not Found | The analysis did not identify the technique. |
| Needs Verification | More information is required. |

**Important:** The scanner provides AI-assisted educational analysis. It does not determine whether a product is medically safe or unsafe. AI findings may be incomplete or incorrect and should be independently verified.

---

## 9. AI Chat Assistant – Clear

Clear is the built-in AI educational assistant.

It helps students explore questions related to:

- Celebrity endorsements.
- Advertising strategies.
- Health risks of pan masala and similar products.
- Areca nut and smokeless tobacco.
- Peer pressure.
- Refusal skills.
- Misleading product claims.
- Critical thinking and media literacy.

### Example Questions

- Why do celebrities promote these products?
- What are the long-term health risks?
- How do I say no to friends?
- Is pan masala without tobacco safe?
- How can I identify surrogate advertising?
- Why do advertisements use emotional music?

### Chatbot Features

- Natural-language questions.
- AI-generated educational responses.
- Suggested questions for students.
- Conversation history during the active browser session.
- Backend communication through Google Apps Script.
- Friendly educational response interface.

The frontend retains a limited recent conversation history when sending messages to the backend.

The chatbot is intended for educational awareness and is not a substitute for professional medical advice.

---

## 10. Interactive Learning Modules

### 10.1 Advertisement Decoder

A fictional advertisement is used to demonstrate how individual visual and textual elements can influence viewers.

Students select each highlighted element to reveal its persuasion technique and a critical-thinking question.

### 10.2 Persuasion Playbook

Introduces six common advertising techniques through simple explanations and examples.

### 10.3 Health Facts

Explains important public health information relating to areca nut, smokeless tobacco, oral health, and addiction.

### 10.4 Media Literacy Quiz

The quiz contains 15 questions covering:

- Celebrity influence.
- Surrogate advertising.
- Health risks.
- Advertising warnings.
- Bandwagon pressure.
- Nicotine addiction.
- Peer pressure.
- Reliable health information.
- Responsible decision-making.

Students receive immediate feedback and an explanation for each answer.

At the end, the platform displays their score and a learning message.

### 10.5 Clear View Pledge

Students can interact with four commitments and track their selections on the page.

The pledge is designed to encourage personal responsibility and positive peer influence.

---

## 11. Project Installation

### Requirements

Before running the project, ensure that you have:

- A Google account.
- Access to Google Apps Script.
- A Gemini API key.
- A modern web browser.
- A code editor such as Visual Studio Code.
- Internet access.

### Step 1 – Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/clear-view.git
```

### Step 2 – Open the Project

```bash
cd clear-view
```

Open the project folder using Visual Studio Code.

### Step 3 – Configure the Frontend

Open the HTML file and locate the backend endpoint configuration:

```javascript
var API_URL = "YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL";
```

Replace the placeholder with your deployed Google Apps Script Web App URL.

### Step 4 – Run the Website

You can run the frontend using a local development server or deploy the HTML file through a suitable web hosting platform.

For example, with the VS Code Live Server extension:

1. Open the HTML file.
2. Right-click the file.
3. Select **Open with Live Server**.
4. Open the local website in your browser.

**Note:** The chatbot and AI scanner require a correctly configured and deployed backend.

---

## 12. Backend Configuration

The backend is implemented using Google Apps Script and communicates with the Gemini API.

### Step 1 – Open Google Apps Script

Visit:

https://script.google.com/

Create a new Apps Script project.

### Step 2 – Add the Backend Code

Copy the backend JavaScript code into the Apps Script editor.

### Step 3 – Configure the Gemini API Key

Generate a Gemini API key through Google AI Studio:

https://aistudio.google.com/apikey

In your Apps Script project:

1. Open **Project Settings**.
2. Locate **Script Properties**.
3. Add a new property.

| Property | Value |
|---|---|
| `GEMINI_API_KEY` | Your Gemini API key |

The API key should be accessed from Script Properties on the server side.

**Never place the Gemini API key directly inside the public HTML or JavaScript frontend.**

### Step 4 – Save the Backend

Save the Apps Script project after configuring the property.

### Step 5 – Deploy as a Web App

1. Select **Deploy**.
2. Choose **New deployment**.
3. Select **Web app**.
4. Configure the execution and access settings appropriately.
5. Deploy the application.
6. Copy the Web App URL.

### Step 6 – Connect the Frontend

Add the deployed Web App URL to the `API_URL` variable in the HTML file.

The frontend uses this endpoint for chatbot and advertisement-scanning requests.

---

## 13. Deployment

Clear View can be hosted using a static website hosting service, while Google Apps Script handles the backend processing.

### Frontend Hosting Options

- GitHub Pages.
- Netlify.
- Cloudflare Pages.
- Other static website hosting platforms.

### Backend Hosting

Google Apps Script Web App.

### Deployment Structure

```text
GitHub Repository
       |
       v
Frontend Hosting
       |
       v
Clear View Website
       |
       v
Google Apps Script Web App
       |
       v
Google Gemini API
```

The frontend and backend are deployed separately.

Updating the frontend does not automatically update the Apps Script backend. Backend changes must be saved and redeployed as required.

---

## 14. Security and Privacy

Security is an important part of an AI-powered web application.

### API Key Protection

- Store the Gemini API key in Google Apps Script Script Properties.
- Do not commit API keys to GitHub.
- Do not include private credentials in frontend JavaScript.
- Do not share private API credentials in screenshots or documentation.

### Backend Protection

- Validate incoming requests.
- Validate uploaded image data and request size.
- Apply appropriate rate limits.
- Handle invalid requests and API failures.
- Avoid returning sensitive internal error details.
- Restrict access to the Apps Script project to trusted editors.

### Image Privacy

Students should not upload personal documents, photographs of people they know, or other sensitive images.

Uploaded advertisements should be used only for the educational analysis intended by the project.

### Public Endpoint

The Google Apps Script Web App URL is included in the frontend because the browser needs it to communicate with the backend.

It is an endpoint, not a secret API key. However, if the deployment permits public access, other people may also be able to send requests to it.

Appropriate request validation, usage limits, and monitoring are recommended.

---

## 15. Educational Impact

Clear View is designed to support students in developing practical media literacy skills.

### Expected Learning Outcomes

After using the platform, students should be better able to:

1. Recognise the influence of celebrity endorsements.
2. Identify common advertising techniques.
3. Understand how emotional messaging affects decisions.
4. Recognise potentially misleading product claims.
5. Understand the importance of reading product information.
6. Distinguish popularity from reliable health evidence.
7. Identify sources of trustworthy health information.
8. Think critically before accepting advertising messages.
9. Respond confidently to peer pressure.
10. Make more informed decisions.

### Educational Value

The project combines technology and awareness education in an interactive format rather than relying only on traditional text-based awareness materials.

AI-assisted analysis gives students an opportunity to examine advertisements they encounter in everyday life.

---

## 16. Future Scope

The project can be expanded with additional features and capabilities.

### 16.1 Multilingual AI Support

Introduce Malayalam, Hindi, and other regional language support to make the platform accessible to more students.

### 16.2 Advanced Advertisement Analysis

Improve the scanner to recognise:

- Product logos.
- Brand identities.
- Text placement.
- Warning labels.
- Visual emphasis.
- Celebrity endorsements.
- More complex advertising patterns.

### 16.3 Student Learning Dashboard

Introduce a dashboard to track quiz performance, completed learning modules, and educational progress.

### 16.4 Teacher Dashboard

Allow teachers to conduct awareness sessions, assign activities, and review classroom-level learning outcomes.

### 16.5 Educational Report Generation

Generate downloadable reports containing advertisement analysis, identified techniques, and student learning summaries.

### 16.6 More Interactive Scenarios

Introduce real-world advertising scenarios, role-playing activities, and decision-making challenges.

### 16.7 Improved AI Fact Verification

Integrate reliable and up-to-date public health references to improve the verification of health-related claims.

### 16.8 Accessibility Improvements

Introduce improved keyboard navigation, screen-reader support, and additional accessibility features.

### 16.9 Responsible AI Improvements

Add stronger safeguards, clearer uncertainty indicators, and improved handling of unsupported AI claims.

---

## 17. Limitations

- AI-generated analysis may contain errors.
- OCR accuracy depends on image quality, text size, language, and image clarity.
- Some advertisements may contain visual or cultural references that are difficult for AI to interpret.
- AI findings do not establish the actual safety of a product.
- The chatbot may occasionally provide incomplete or inaccurate information.
- Internet access is required for backend AI functionality.
- The current frontend does not provide a persistent student account or learning-history system.
- The pledge interaction is currently a browser-side interaction and is not a verified or centrally stored student commitment.

These limitations should be considered when using the platform in an educational environment.

---

## 18. Disclaimer

Clear View is an educational media literacy and health awareness project.

It is designed to explain advertising techniques and promote awareness about the potential health risks associated with areca nut and smokeless tobacco products.

The AI advertisement scanner provides educational observations and does not issue medical, legal, or product-safety certifications.

The information presented on the website should not replace professional medical advice. Students or individuals with health concerns should consult a qualified healthcare professional.

For reliable information, refer to recognised public health organisations and official health resources.

---

## 19. License

Choose an appropriate open-source license before distributing this project publicly.

For example, the MIT License permits reuse and modification subject to its terms.

If you choose MIT, include a `LICENSE` file containing the complete license text.

---

## Project Summary

**Clear View – See Through the Ad** demonstrates how Artificial Intelligence can be used as an educational tool to improve media literacy and health awareness among students.

By combining AI-powered advertisement analysis, OCR, interactive learning modules, and an educational chatbot, the project encourages students to question advertising messages instead of accepting them at face value.

The central message is simple:

**Think critically. Question advertisements. Check the facts. Make informed choices.**

---

### Project Keywords

`Artificial Intelligence` `Media Literacy` `Health Awareness` `Gemini AI` `Google Apps Script` `Tesseract.js` `OCR` `Advertisement Analysis` `Surrogate Advertising` `Student Awareness` `Educational Technology` `JavaScript` `HTML` `CSS`
