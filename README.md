# Agentic Travel Planner

An AI-powered smart travel planner built with a multi-agent workflow. The application helps users generate personalized travel itineraries using AI agents, real-time search, and an interactive Streamlit interface.

## Overview

Agentic Travel Planner is designed to simplify trip planning by generating detailed travel plans based on user preferences such as destination, duration, budget, and interests. The system uses multiple AI agents to research, organize, and present useful travel recommendations in a structured format.

## Screenshots

### Input Interface

![Agentic Travel Planner Screenshot 1](screenshots/screenshot1.png)

### Travel Planning Output

![Agentic Travel Planner Screenshot 2](screenshots/screenshot2.png)

### Generated Itinerary / Export View

![Agentic Travel Planner Screenshot 3](screenshots/screenshot3.png)

## Features

- AI-powered travel itinerary generation
- Multi-agent workflow for planning and research
- Destination-based recommendations
- Day-wise travel plan generation
- Budget-aware suggestions
- Streamlit-based interactive user interface
- Real-time search support using API integration
- Local LLM support through Ollama
- Export-ready travel plan output

## Tech Stack

- Python
- Streamlit
- LangChain
- LangGraph
- Ollama
- Google Serper API
- python-dotenv
- FPDF

## Project Structure

```text
Agentic-travel-planner/
├── agents/
│   ├── activity_agent.py
│   ├── food_agent.py
│   ├── hotel_agent.py
│   ├── itinerary_agent.py
│   └── search_agent.py
├── travel_agent.py
├── utils_export.py
├── requirements.txt
├── .env
├── screenshot1.png
├── screenshot2.png
├── screenshot3.png
└── README.md