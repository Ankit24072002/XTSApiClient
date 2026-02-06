XTS API Client (C#)

A complete C# console-based implementation of the XTS Market Data APIs, developed as part of an assignment.
This project demonstrates API integration, OHLC data handling, and WebSocket-based market data streaming using clean architecture and production-style coding practices.

🚀 Features Implemented
1. Market Data Login

Authenticates using API Key and Secret Key

Stores and reuses authentication token

Adds token automatically to all subsequent API requests

2. OHLC Data Retrieval

Fetches OHLC (Open, High, Low, Close) data

Supports both array-based and CSV-based API responses

Converts raw data into strongly typed C# objects

Demonstrates OHLC retrieval for Top 5 NIFTY 50 stocks

Handles Unix timestamps and formatted date-time values

3. Market Data Streaming (WebSocket – Sandbox)

Simulated WebSocket streaming (sandbox implementation)

Supports:

Touchline (Last traded price)

Market depth updates

Uses event-driven architecture

Runs continuous streaming for a fixed duration

🧱 Project Architecture
XTSApiClient/
│
├── Models/
│   ├── InstrumentModels.cs
│   ├── LoginModels.cs
│   └── OHLCModels.cs
│
├── Services/
│   ├── XTSClient.cs
│   └── MarketDataSocket.cs
│
└── Program.cs

Folder Responsibilities

Models

Contains all API request/response data structures

Keeps business entities isolated and reusable

Services

XTSClient handles REST API communication (Login + OHLC)

MarketDataSocket handles WebSocket-style streaming

Program.cs

Entry point of the application

Demonstrates all features step-by-step

🔧 Technologies Used

.NET (C#)

HttpClient

System.Text.Json

Asynchronous Programming (async/await)

Event-based architecture

▶️ How to Run

Clone the repository:

git clone https://github.com/<your-username>/XTSApiClient.git


Navigate to project directory:

cd XTSApiClient


Restore dependencies:

dotnet restore


Run the application:

dotnet run

🔐 Configuration

Update the following constants in Program.cs:

private const string BASE_URL = "https://xts.rmoneyindia.co.in:3000";
private const string SOCKET_URL = "https://xts.rmoneyindia.co.in:3000";
private const string API_KEY = "YOUR_API_KEY";
private const string SECRET_KEY = "YOUR_SECRET_KEY";


⚠️ Do not commit real credentials to GitHub

📌 Sample Output

Successful market data login

OHLC data fetch for NIFTY 50 stocks

Live market data streaming logs

Graceful error handling and clean console output

✅ Assignment Coverage

✔ API Authentication
✔ OHLC Data Download
✔ Data Parsing & Conversion
✔ WebSocket Streaming
✔ Clean Code Structure
✔ Error Handling
✔ Professional Console Output

📄 Notes

WebSocket streaming is implemented in sandbox mode for demonstration purposes

The architecture is easily extendable to real-time Socket.IO or WebSocket libraries.
