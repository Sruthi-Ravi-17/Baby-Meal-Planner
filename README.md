Baby Meal Planner with Gemini Safety Agent

An AI-powered baby meal planner that generates a safe weekly meal plan using a Gemini-based safety agent to automatically handle food allergies.

📌 Overview

This project generates a 7-day baby meal plan (breakfast, lunch, and dinner) while ensuring meals are safe for infants with food allergies. The system integrates the Google Gemini API to validate food safety and automatically replace unsafe meals with safe alternatives.

📂 Repository Structure

baby-meal-planner.ipynb – Main notebook containing the full implementation

README.md – Project documentation

⚙️ How It Works

The application follows an agent-based architecture:

Planner Agent – Generates a weekly meal schedule from predefined recipes

Safety Agent – Uses Gemini (called exactly once) to check if egg is unsafe for babies with egg allergy

Evaluation Agent – Ensures no allergic ingredients remain in the final plan

Orchestrator Agent – Manages the workflow and stores results in memory

🤖 Gemini Integration

Library: google-generativeai

Model: models/gemini-2.5-flash

Safety validation is cached to guarantee a single Gemini API call per runtime

System metrics confirm API usage compliance

📊 Output

The program produces:

A weekly baby meal plan (Breakfast, Lunch, Dinner)

Automatic replacement of unsafe meals

System metrics including:

Iterations run

Gemini API calls

Gemini enablement status

🚀 How to Run

Open baby-meal-planner.ipynb in Google Colab or Jupyter

Install required dependencies

Add your Gemini API key

Run all cells to generate the meal plan

✅ Features

Allergy-aware meal planning

Gemini-powered safety validation

Deterministic and reproducible output

Modular and extensible design

GitHub and Colab ready

⚠️ Notes

Designed for educational and prototype use

Recipes and allergens can be extended easily

CSV export can be added if required
