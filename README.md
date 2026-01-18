# CareerCompass AI

CareerCompass AI is a cutting-edge, AI-powered career counseling platform designed to provide personalized and insightful guidance. It helps users discover their ideal career paths by synthesizing their unique skills, interests, and personality traits into actionable recommendations.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation & Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [Running Tests](#running-tests)

## Features

-   **AI-Powered Resume Analysis**: Upload your resume, and the AI will extract key skills and experiences to identify suitable career matches.
-   **Personalized Onboarding**: A multi-step onboarding process captures user interests, personality traits (based on the Big Five model), and career priorities.
-   **Data-Driven Recommendations**: Receive three highly personalized and non-obvious career recommendations, complete with data-driven reasons, skill gap analysis, and actionable next steps.
-   **Visual Career Map**: Explore a radar chart of 10 potential careers, scored on both "suitability" and "novelty," to discover paths you may not have considered.
-   **Interactive AI Career Coach**: Chat with an AI coach to dive deeper into your recommendations, ask questions, and plan your professional journey.
-   **Responsive Design**: A clean, modern, and fully responsive UI built with ShadCN UI and Tailwind CSS.

## Tech Stack

-   **Framework**: [Next.js](https://nextjs.org/) (App Router)
-   **Language**: [TypeScript](https://www.typescriptlang.org/)
-   **Styling**: [Tailwind CSS](https://tailwindcss.com/)
-   **UI Components**: [ShadCN UI](https://ui.shadcn.com/)
-   **AI/Generative**:
    -   [Genkit](https://firebase.google.com/docs/genkit) for AI flow orchestration.
    -   [Google Gemini](https://deepmind.google.com/technologies/gemini/) & [NVIDIA NIMs](https://build.nvidia.com/explore/discover) for generative models.
-   **Backend & Auth**: [Firebase](https://firebase.google.com/) (Authentication, Firestore, Storage)
-   **Forms**: [React Hook Form](https://react-hook-form.com/)
-   **Schema Validation**: [Zod](https://zod.dev/)

## Architecture Overview

This project uses a decoupled architecture where the frontend and AI backend run as separate processes.

-   **Frontend**: A standard Next.js application serves the user interface. It is responsible for all client-side interactions, routing, and rendering of React components.
-   **AI Backend**: [Genkit](https://firebase.google.com/docs/genkit) runs as a separate Node.js server. The Next.js frontend communicates with this server via API calls to execute complex, multi-step AI flows (e.g., resume analysis, recommendation generation). This separation allows the AI logic to be developed, tested, and scaled independently of the UI.

## Project Structure

The `src/` directory is organized as follows:

```
src
├── ai/                # All Genkit AI flows and related configurations.
├── app/               # Next.js App Router: pages, layouts, and routes.
├── components/        # Reusable React components, including UI primitives from ShadCN.
├── contexts/          # Global React contexts (e.g., for Auth and App state).
├── hooks/             # Custom React hooks for shared logic.
└── lib/               # Utility functions, library configurations (e.g., Firebase).
```

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

-   [Node.js](https://nodejs.org/) (v20 or later recommended)
-   [npm](https://www.npmjs.com/)
-   A [Firebase project](https://console.firebase.google.com/).

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Shaheennazir/careercompassai.git
    cd careercompassai
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env.local` file in the root of the project. You will need API keys for Google AI and NVIDIA, as well as your Firebase project configuration.

    ```env
    # .env.local

    # AI Provider Keys
    GEMINI_API_KEY=your_google_ai_api_key
    NVIDIA_API_KEY=your_nvidia_api_key

    # Firebase Configuration
    NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-firebase-project-id
    NEXT_PUBLIC_FIREBASE_APP_ID=your-firebase-app-id
    NEXT_PUBLIC_FIREBASE_API_KEY=your-firebase-api-key
    NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-firebase-auth-domain
    NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-firebase-storage-bucket
    ```

    -   Get your Google AI key from [Google AI Studio](https://aistudio.google.com/app/apikey).
    -   Get your NVIDIA key from the [NVIDIA API Catalog](https://build.nvidia.com/explore/discover).
    -   Find your Firebase config in your Firebase project settings.

4.  **Update Firebase Configuration:**
    The project uses a local Firebase configuration file at `src/lib/firebase.ts`. You must replace the placeholder credentials in this file with your own Firebase project configuration, or preferably, load them from the environment variables you just set.

## Running the Application

The application runs on two parallel processes: one for the Next.js frontend and one for the Genkit AI flows. You will need to open two separate terminal windows.

-   **Terminal 1: Start the Next.js app:**
    ```bash
    npm run dev
    ```
    The app will be available at `http://localhost:9002`.

-   **Terminal 2: Start the Genkit server:**
    ```bash
    npm run genkit:dev
    ```
    This starts the local Genkit development server, which your Next.js app will call for AI features.

## Running Tests

The repository includes scripts for running tests on the AI flows.

-   **Test the chatbot flow:**
    ```bash
    npm run test:chatbot
    ```
-   **Test all major AI flows:**
    ```bash
    npm run test:flows
    ```