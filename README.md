
# Food Tracker AI Agent

### AI-Powered Nutrition Tracking Automation | n8n · AI Agents · Slack · Telegram · Airtable

An AI-powered food tracking system that transforms food information shared through text, images, and audio into structured nutrition records.

The system integrates Slack and Telegram as user-facing platforms, uses AI Agents to analyse incoming food information, and automatically stores the processed nutrition data in Airtable. Image inputs are also uploaded to Google Drive for reference and storage.

---

## 📚 Project Documentation

The complete project documentation covers the system architecture, multimodal input processing, AI Agent workflows, nutrition data extraction, Airtable integration, and application outputs.

**[View Complete Food Tracker AI Agent Documentation (PDF)](./pdf_documentation/food_tracker_ai_agent_project_documentation.pdf)**

The document includes the overall workflow diagrams, Slack and Telegram execution evidence, image-processing examples, Google Drive uploads, and Airtable nutrition records.

---

## 🎯 Project Overview

The Food Tracker AI Agent was developed to simplify food and nutrition tracking through conversational interactions.

Instead of manually entering nutritional information, users can submit food details through Slack or Telegram using three input formats:

- Text descriptions of food.
- Images of meals.
- Audio messages.

The system identifies the incoming input type, routes it through the appropriate processing path, and uses AI Agents to analyse the provided information.

The extracted nutrition details are structured and stored as Airtable records. The processed result is then returned to the platform from which the request originated.

The architecture supports both Slack and Telegram through a shared processing approach while maintaining platform-specific response routing.

---

## ✨ Key Capabilities

### 🍽️ Multimodal Food Input

- **Text-Based Tracking:** Accepts food descriptions through conversational messages.
- **Image-Based Tracking:** Analyses uploaded meal images using an AI Agent.
- **Audio-Based Tracking:** Accepts audio messages through the dedicated audio-processing workflow.
- **Input Classification:** Identifies whether the incoming request contains text, an image, or audio.
- **Platform-Aware Processing:** Handles incoming requests from both Slack and Telegram.

### 🧠 AI-Powered Nutrition Analysis

- Extracts relevant food information from incoming inputs.
- Identifies food type and prepares structured nutrition data.
- Generates nutritional breakdowns using the configured AI processing instructions.
- Produces meal descriptions and AI-generated analysis and insights.
- Uses structured output parsing to organise the extracted information.

### 📊 Automated Nutrition Records

- Creates structured Airtable records from processed food information.
- Organises food descriptions and nutrition values into dedicated fields.
- Records date and time information.
- Stores food images in Google Drive where applicable.
- Maintains image references alongside the corresponding nutrition records.

### 🔄 Cross-Platform Integration

- Supports Slack and Telegram as input and output platforms.
- Dynamically routes processed results back to the originating platform.
- Uses shared processing logic for different input types.
- Maintains a consistent nutrition-reporting format across supported platforms.

---

## 🏗️ System Architecture

The automation follows a modular workflow architecture that separates input handling, AI processing, structured data preparation, storage, and response delivery.

### 1. Platform Input & Validation

The workflow receives incoming messages from Slack or Telegram.

Initial validation checks the incoming user information and determines whether the request should continue through the processing pipeline.

A subsequent conditional routing step identifies the incoming data type:

| Input Type | Processing Route |
|---|---|
| Text | Directly routed to the text-processing AI Agent |
| Image | Retrieves the file and processes its binary data before AI analysis |
| Audio | Routed through the dedicated audio-processing workflow |

This classification ensures that different input formats are handled using their respective processing paths.

### 2. Text Processing Workflow

Text messages are passed directly to the AI Agent.

The Agent processes the user's food description according to its configured instructions and generates structured output using an output parser.

The prepared data then passes through a Merge node and subsequent routing logic.

The workflow determines the appropriate field-mapping path, prepares the required Airtable fields, and creates the nutrition record.

### 3. Image Processing Workflow

Image inputs follow a separate processing path.

The workflow:

1. Retrieves the incoming image using the platform's file retrieval operation.
2. Downloads the image as binary data through an HTTP Request node.
3. Adjusts the image quality from high to medium for AI processing.
4. Passes the processed image to an AI Agent.
5. Analyses the food image according to the configured structured output requirements.
6. Prepares the extracted nutrition information for Airtable record creation.
7. Uploads the original food image to Google Drive for storage and reference.

The processed nutrition record and image reference are then incorporated into the data-management process.

### 4. Audio Processing Workflow

Audio messages are supported through a dedicated Telegram audio-trigger workflow.

The incoming audio is routed through its corresponding processing path and incorporated into the overall nutrition-tracking architecture.

The processed result is delivered back through the relevant user interaction platform.

### 5. Data Preparation & Airtable Integration

After the AI processing stage, the extracted information is passed through merge and routing logic.

The workflow prepares the appropriate fields before creating the Airtable record.

The structured nutrition information includes:

- Date
- Time
- Food type
- Protein
- Carbohydrates
- Fat
- Energy / calories
- Meal description
- AI analysis and insights
- Food image reference, where applicable

The records are organised in Airtable, providing a centralised view of the processed food entries.

### 6. Platform-Based Response Delivery

After the Airtable record is created, a final routing step identifies the originating platform.

| Originating Platform | Response Destination |
|---|---|
| Slack | Processed nutrition report is sent to Slack |
| Telegram | Processed nutrition report is sent to Telegram |

This allows the system to use a shared nutrition-processing architecture while returning results through the appropriate platform.

---

## 🔁 End-to-End Processing Flow

The overall system follows this sequence:

1. User submits food information through Slack or Telegram.
2. Incoming request is validated.
3. Input type is identified as text, image, or audio.
4. The relevant processing workflow is executed.
5. The AI Agent analyses the food information.
6. Structured output is generated and prepared.
7. Required fields are mapped for Airtable.
8. Image files are uploaded to Google Drive when applicable.
9. A nutrition record is created in Airtable.
10. The processed result is returned to the originating platform.

---

## 📊 Nutrition Data Structure

Each processed food entry is organised into a structured nutrition record.

| Field | Description |
|---|---|
| Date | Date associated with the food entry |
| Time | Recorded time |
| Food Type | Identified food or meal |
| Protein (g) | Estimated protein content |
| Carbs (g) | Estimated carbohydrate content |
| Fat (g) | Estimated fat content |
| Energy (kcal) | Estimated energy content |
| Description | Meal description |
| AI Food Analysis | AI-generated analysis and insights |
| Food Image | Associated image reference where available |

**Note:** Nutritional values generated from food descriptions or images are AI estimates, not laboratory measurements.

---

## 🛠️ Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| AI Agents | Food identification and nutrition analysis |
| Slack | User input and nutrition report delivery |
| Telegram Bot API | User input and nutrition report delivery |
| Airtable | Structured nutrition record storage |
| Google Drive | Food image storage and references |
| HTTP Request | Image binary retrieval |
| Code Nodes | Data transformation and field preparation |
| Structured Output Parser | Organised AI-generated nutrition data |
| Merge Node | Combines processed data paths |
| Switch / IF Nodes | Conditional routing and input classification |

---

## 🖼️ Architecture & Implementation Evidence

The complete workflow diagrams and practical execution evidence are included in the project documentation.

The PDF contains:

- Slack image-trigger workflow.
- Slack text-trigger workflow.
- Telegram audio-trigger workflow.
- Slack nutrition report output.
- Telegram nutrition report output.
- Airtable nutrition records.
- Google Drive image upload evidence.
- Example food and nutritional breakdowns.

**[Explore the Complete Workflow & Execution Documentation](./pdf_documentation/project_documentation.pdf)**

---

## 🎥 Demonstration Videos & Implementation Access

Detailed project demonstration recordings have been retained to showcase the workflow architecture, implementation, testing, and actual execution behaviour.

These recordings explain how the different input formats are processed, how the AI Agents generate structured nutrition information, how the data is stored in Airtable, and how the results are delivered through Slack and Telegram.

### Why the Demonstrations Are Not Publicly Uploaded

The recordings contain environment-specific implementation information, including connected-account details, platform identifiers, and other configuration-related information.

To avoid exposing sensitive information or operational details, the demonstration recordings are being retained privately rather than uploaded to a public video platform.

The recordings are available for a controlled technical walkthrough when required for project evaluation or an authorised technical review.

### Complete n8n Workflow JSON Exports

The complete n8n workflow JSON exports have also been retained separately.

They are not uploaded to this public repository or hosted in a separate private GitHub repository. This is a deliberate decision to protect the complete workflow implementation and environment-specific configuration from unrestricted distribution.

The workflow exports can be made available for an authorised technical review after sensitive credentials, identifiers, and environment-specific values have been removed or safely substituted.

The public repository therefore focuses on the project's architecture, documentation, screenshots, and implementation evidence without exposing the complete underlying workflow assets.

---

## 🏁 Project Outcome

The Food Tracker AI Agent demonstrates how multimodal AI processing can be integrated with workflow automation to simplify nutrition tracking.

By supporting text, image, and audio inputs across Slack and Telegram, the system provides multiple ways for users to submit food information.

AI-based analysis transforms the incoming information into structured nutrition records, while Airtable provides organised storage and Google Drive maintains associated food images.

The result is a cross-platform nutrition-tracking automation system combining multimodal input handling, AI-based food analysis, structured data management, and automated response delivery.

