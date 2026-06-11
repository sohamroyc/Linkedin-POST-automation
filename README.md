# 🤖 AI LinkedIn Content Automation Engine

An autonomous, scheduling-driven **n8n workflow** designed to research topics, draft engaging copy, generate custom visual assets, orchestrate human review, and publish automated updates to LinkedIn. 

Built for modern creators and builders in public, it connects **Google Workspace**, **Gemini 2.5 Flash**, **Tavily Search**, **Hugging Face (FLUX.1)**, and the **LinkedIn API** into a seamless, hands-free content marketing machine.

---

## 📌 Table of Contents
1. [Workflow Architecture](#-workflow-architecture)
2. [Key Features](#-key-features)
3. [Pipelines Overview](#-pipelines-overview)
4. [Prerequisites & Connections](#-prerequisites--connections)
5. [Database & Document Schemas](#-database--document-schemas)
6. [Prompting & Content Pillars](#-prompting--content-pillars)
7. [Installation & Setup](#-installation--setup)
8. [Extensibility (Twitter & Instagram)](#-extensibility-twitter--instagram)

---

## 🏗 Workflow Architecture

The engine is split into two asynchronous cron pipelines to separate **generation** (which requires review/approval) and **publishing** (which acts on approved posts).

```mermaid
graph TD
    %% Styling
    classDef trigger fill:#FF7F50,stroke:#333,stroke-width:2px,color:#fff;
    classDef google fill:#4285F4,stroke:#333,stroke-width:2px,color:#fff;
    classDef ai fill:#9370DB,stroke:#333,stroke-width:2px,color:#fff;
    classDef tool fill:#4682B4,stroke:#333,stroke-width:2px,color:#fff;
    classDef disabled fill:#a0a0a0,stroke:#333,stroke-dasharray: 5 5,color:#fff;

    %% Pipeline 1: Generation
    subgraph GenFlow [1. Content Generation Pipeline - Daily 5:00 AM]
        T1([Schedule Trigger: 5:00 AM]) --> GS1[Google Sheets: Get Past Ideas]
        GS1 --> Code1[JavaScript Code: Join Ideas]
        Code1 --> GD1[Google Docs: Get Roadmap Document]
        GD1 --> IG[LangChain Agent: Idea Generator]
        
        %% LangChain Agent Components
        Gemini[(Google Gemini 2.5 Flash)] <--> IG
        Tavily[HTTP Tool: Tavily Search] <--> IG
        Parser[Structured Output Parser] -.-> IG
        
        IG --> HF[HTTP Request: HF FLUX.1-schnell]
        HF --> GDrive1[Google Drive: Save Image]
        GDrive1 --> GS2[Google Sheets: Save Post with status 'review']
    end

    %% Pipeline 2: Publishing
    subgraph PubFlow [2. Content Publishing Pipeline - Daily 4:00 PM]
        T2([Schedule Trigger: 4:00 PM]) --> GS3[Google Sheets: Get Ready Posts]
        GS3 --> Limit[Limit Node: Pick One]
        Limit --> GDrive2[Google Drive: Download Image]
        GDrive2 --> LI[LinkedIn: Publish Post]
        LI --> GS4[Google Sheets: Update Status to 'posted']
    end

    %% Inactive flows
    subgraph Inactive [3. Future Extensions - Disabled]
        Limit -.-> X[Twitter/X Node]
        Limit -.-> PrepInsta[Set: Prepare Instagram Data]
        PrepInsta -.-> InstaContainer[Facebook Graph: Create Media Container]
        InstaContainer -.-> WaitInsta[Wait Node]
        WaitInsta -.-> PublishInsta[Facebook Graph: Publish to Instagram]
    end

    %% Classes
    class T1,T2 trigger;
    class GS1,GS2,GS3,GS4,GD1,GDrive1,GDrive2 google;
    class IG,Gemini,HF ai;
    class Tavily,Code1,Parser,Limit tool;
    class X,PrepInsta,InstaContainer,WaitInsta,PublishInsta disabled;
```

---

## 🌟 Key Features

*   **Context-Aware Content**: Integrates a Google Docs roadmap (e.g. Health Mitra project roadmap) and automatically checks a Google Sheets log of past posts to guarantee zero repeats and sequential milestone updates.
*   **Web Research Agent**: Uses **Tavily Advanced Search** to retrieve current facts, statistics, and industry trends on the fly during generation.
*   **Structured AI Generation**: Outputs standard JSON containing post names, hooks, ideas, full-length body texts, and precise image generator prompts.
*   **Asset Creation & Sync**: Automatically generates high-quality visual graphics using the state-of-the-art **FLUX.1-schnell** image model via Hugging Face Inference and uploads them directly to a dedicated Google Drive folder.
*   **Human-in-the-Loop Review**: Newly generated posts are parked in a spreadsheet with a status of `review`. Once verified/approved, changing the status to `ready` registers it for publishing.
*   **Rate-Limited Publishing**: A daily trigger pulls ready posts, picks the top draft, publishes the copy and downloaded image to LinkedIn, and marks the item as `posted`.

---

## 🔄 Pipelines Overview

### 1. Content Generation Pipeline (Daily @ 5:00 AM)
1.  **Schedule**: Runs automatically at 5:00 AM every morning.
2.  **History Check**: Pulls all rows from the Google Sheet storing past ideas, extracts the text fields, and joins them using custom JavaScript code into a single context string.
3.  **Roadmap Input**: Fetches the latest product roadmap details from a Google Doc.
4.  **Agent Evaluation**: The LangChain Agent (`gemini-2.5-flash`) ingests the roadmap and previous posts list. It identifies the next milestone and researches relevant statistics/trends using Tavily.
5.  **Drafting**: The agent constructs a LinkedIn post structure conforming to defined content pillars.
6.  **Image Synthesis**: The agent's structured image description is sent to Hugging Face to run the FLUX model, which returns the compiled image.
7.  **Fulfillment**: The image file is saved in Google Drive, and its web link is saved alongside the drafted post text in the Google Sheets database under `review` status.

### 2. Content Publishing Pipeline (Daily @ 4:00 PM)
1.  **Schedule**: Runs at 4:00 PM every afternoon.
2.  **Filtering**: Queries the Google Sheets database to pull all rows with status `ready`.
3.  **Selection**: Isolates the oldest/top draft using a `Limit (Pick One)` node.
4.  **Retrieval**: Downloads the generated image directly from Google Drive.
5.  **Publishing**: Posts the caption copy and downloads/attachments directly to your LinkedIn feed.
6.  **Update**: Rewrites the status of the published spreadsheet row to `posted`.

---

## 🔑 Prerequisites & Connections

Ensure you configure the following connections within your n8n instance:

| Service / Resource | Connection Method | Required Keys / Scopes | Node Name in Workflow |
| :--- | :--- | :--- | :--- |
| **Google Sheets** | OAuth2 API | `spreadsheets` | `Get Past Ideas`, `Save Post`, `Get Ready Posts` |
| **Google Drive** | OAuth2 API | `drive`, `drive.readonly` | `Save Image`, `Download Image` |
| **Google Docs** | OAuth2 API | `documents.readonly` | `Get a document` |
| **Google Gemini** | API Key | `gemini-2.5-flash` model access | `Google Gemini Chat Model` |
| **Tavily API** | Authorization Bearer | Tavily API Key | `HTTP Request` |
| **Hugging Face** | Authorization Bearer | Access Token for FLUX.1 | `HTTP Request1` |
| **LinkedIn** | OAuth2 API | Member Social / Organization Share Scopes | `Publish Post` |

---

## 📊 Database & Document Schemas

To prevent execution errors, organize your external files according to the following configurations:

### 1. The Post Sheets Database (`Photo post`)
Create a Google Sheet with the exact column headers:
*   **`name`**: A short identifier for the post.
*   **`idea`**: The structural logic or category (e.g. *Timeless Principle, Case Study, Growth Hack, Controversial Ad*).
*   **`text`**: The final markdown body of the LinkedIn post.
*   **`image`**: The Google Drive web-view link of the synthesized graphic.
*   **`status`**: The state control string (Valid values: `review` *(default)*, `ready`, `posted`).

### 2. Google Docs Roadmap Document
Ensure this document contains a structured project roadmap detailing completed features, active builds, and upcoming projects. The agent parses this content to identify upcoming milestones.

---

## 🎨 Prompting & Content Pillars

The workflow incorporates a predefined instruction template that guides the Gemini 2.5 Flash agent:

1.  **Role Designation**: An expert LinkedIn creator focused on B2B/B2C marketing, sales, startups, and brand building.
2.  **Voice & Style**: "Founder building in public," authentic, engaging, maximum 250 words.
3.  **Content Buckets**:
    *   **Timeless Principles**: Derived from classic psychology and marketing literature (e.g. Cialdini, Ogilvy, Hormozi).
    *   **Case Studies**: Breakdowns of viral ads or campaigns.
    *   **Growth Hacks**: Latest actionable tactics backed by search data.
    *   **Controversial Ads**: Critiques of polarising advertisements.
4.  **Visual Design System**: Image generation prompts are hard-constrained to output clean, minimalist designs (silhouettes, stick figures, high empty space, Inter font, bold typography) strictly on a **black background with grainy film texture**.

---

## ⚙️ Installation & Setup

1.  **Import the Workflow**:
    *   Open your n8n workspace.
    *   Click on the top-right menu and choose **Import from File**.
    *   Upload `LINKEDIN POST AUTOMATION.json`.
2.  **Re-link Credentials**:
    *   Configure your Google credentials for Google Sheets, Google Docs, and Google Drive nodes.
    *   Connect Gemini credentials to the `Google Gemini Chat Model` node.
    *   Add your Tavily authorization token in the `HTTP Request` node.
    *   Configure your Hugging Face API key in the `HTTP Request1` (FLUX image generation) node.
    *   Authenticate your LinkedIn Profile OAuth2 credential in the `Publish Post` node.
3.  **Link Spreadsheet & Document IDs**:
    *   In the Google Sheets nodes, replace the placeholder IDs with your own Google Sheet URL/ID.
    *   In `Get a document`, link your specific roadmap document.
4.  **Activate Workflow**:
    *   Toggle the workflow state in n8n from **Inactive** to **Active**.

---

## 🚀 Extensibility (Twitter & Instagram)

The workflow includes pre-built but disabled nodes to publish content to other channels simultaneously:
*   **Twitter (X)**: A node to automatically post text copy. To activate, set up a Twitter developer developer account and toggle the node on.
*   **Instagram**: Pre-configured nodes to map images and captions to the Facebook Graph API. You can activate these by creating an Instagram Professional account connected to a Facebook page, specifying your page container node, and enabling the nodes.
