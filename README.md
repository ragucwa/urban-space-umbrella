[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/MicrosoftDocs/mslearn-advanced-copilot)

# Apply advanced GitHub Copilot techniques
Discover new ways to leverage advanced GitHub Copilot techniques within a Python repository to implement an interactive HTML form and an Application Programming Interface (API) endpoint. 
Gain more practical experience by using this repository that contains a Python Web Application that hosts a Travel Weather API.


## Requirements

1. Enable your [GitHub Copilot service](https://github.com/github-copilot/signup)
1. Open [this repository with Codespaces](https://codespaces.new/MicrosoftDocs/mslearn-copilot-codespaces-python)

## 💪🏽 Exercise
The current API is not exposing country/{country} which needs to be implemented to list cities. The route should allow only GET HTTP requests with a JSON response providing information from the historical high and low for that country, city, and given month.

As with any implementation, this addition should include at least one test function to work with the pytest runner and test framework. 

### 🛠 Step 1: Add a new route 
On our first exercise we will create a new route in our API. Go to the main.py file, and by using the inline chat with the following command `ctrl` + `i` (on Windows) or  `cmd` + `i`(on Mac) ask GitHub Copilot to help you create a new API that shows you the cities of a country. 

`> Create a new route that exposes the cities of a country.`


This prompt should give you something similar like this:


```python
# Create a new route that exposes the cities of a country:
@app.get('/countries/{country}')
def cities(country: str):
    return list(data[country].keys())

```
Note: Try your new route and refine your prompt until the result is as desired.

### 🔎 Step 2: Create a test
Now that you have created a new route, let's create a test with Copilot Chat for this route that uses Spain as the country. Remember to select your code and ask Copilot Chat to help you with this specific API that we just have created.

`> /tests help me to create a new test for this route that uses Spain as the country.`

![Copilot Chat image example](./images/ideascopilot.png)


Once Copilot has helped you to create your test, try it. If this is not functioning as expected, feel free to share those details with Copilot in the chat. For example:

`> This test is not quite right, it is not including cities that doesn't exist. Only Seville is part of the API.`


It should give you another solution. Keep trying until you achieve the desired result.

### 🐍 Step 3: Use an agent to write the project
During this step we will be using an agent (workspace) to write the project documentation on how to run this project. In the GitHub Copilot Chat, we will try the following prompt:

`> @workspace help me to use an agent to write the project documentation on how to run it .`

Finally, verify the new endpoint is working by trying it out by going to the `/docs` endpoint and confirming that the endpoint shows up.


🚀 Congratulations, through the exercise, you haven't only used copilot to generate code but also done it in an interactive and fun way! You can use GitHub Copilot to not only generate code, but write documentation, test your applications and more.

---

## 📋 Project Documentation: How to Run the Travel Weather API

This project is a **FastAPI-based Travel Weather API** that provides historical weather data for various countries, cities, and months. Below is a comprehensive guide on how to set up, run, and interact with the application.

### 🏗️ Project Overview

The Travel Weather API is built with:
- **FastAPI**: Modern Python web framework for building APIs
- **Python 3.10**: Core programming language
- **Uvicorn**: ASGI server for running the FastAPI application
- **Pytest**: Testing framework for unit tests

### 📁 Project Structure

```
mslearn-advanced-copilot/
├── main.py              # Main FastAPI application
├── requirements.txt     # Python dependencies
├── weather.json         # Historical weather data
├── test_main.py         # Test suite
├── pyproject.toml       # Python project configuration
├── Dockerfile           # Container configuration
├── devcontainer.json    # Dev container settings
├── static/              # Static files
│   └── openapi.json     # OpenAPI schema
└── images/              # Documentation images
```

### 🚀 Getting Started

#### Prerequisites

- Python 3.10 or higher
- pip (Python package manager)
- Git (for cloning the repository)

#### Option 1: Run with GitHub Codespaces (Recommended)

1. **Open in Codespaces**: Click the "Open in GitHub Codespaces" badge at the top of this README
2. **Wait for setup**: The dev container will automatically install all dependencies
3. **Start the server**: Run the following command in the terminal:
   ```bash
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
   ```

#### Option 2: Local Development Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/MicrosoftDocs/mslearn-advanced-copilot.git
   cd mslearn-advanced-copilot
   ```

2. **Create a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Start the server**:
   ```bash
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
   ```

#### Option 3: Using Docker

1. **Build the Docker image**:
   ```bash
   docker build -t travel-weather-api .
   ```

2. **Run the container**:
   ```bash
   docker run -p 8000:8000 travel-weather-api
   ```

### 🌐 Accessing the API

Once the server is running, you can access:

- **API Documentation**: http://localhost:8000/docs (Interactive Swagger UI)
- **Alternative Docs**: http://localhost:8000/redoc (ReDoc interface)
- **Root Endpoint**: http://localhost:8000/ (redirects to /docs)

### 📡 API Endpoints

The API provides the following endpoints:

#### 1. **Get All Countries**
- **Endpoint**: `GET /countries`
- **Description**: Returns a list of all available countries
- **Response**: Array of country names
- **Example**: 
  ```bash
  curl http://localhost:8000/countries
  ```

#### 2. **Get Cities by Country**
- **Endpoint**: `GET /countries/{country}`
- **Description**: Returns all cities available for a specific country
- **Parameters**: 
  - `country`: Country name (e.g., "Spain", "England")
- **Example**: 
  ```bash
  curl http://localhost:8000/countries/Spain
  ```

#### 3. **Get Monthly Weather Data**
- **Endpoint**: `GET /countries/{country}/{city}/{month}`
- **Description**: Returns historical high and low temperatures for a specific location and month
- **Parameters**: 
  - `country`: Country name
  - `city`: City name
  - `month`: Month name (e.g., "January", "February")
- **Example**: 
  ```bash
  curl http://localhost:8000/countries/Spain/Seville/January
  ```

### 🧪 Running Tests

The project includes a comprehensive test suite using pytest:

1. **Run all tests**:
   ```bash
   pytest
   ```

2. **Run tests with verbose output**:
   ```bash
   pytest -v
   ```

3. **Run specific test file**:
   ```bash
   pytest test_main.py
   ```

### 📊 Sample Data

The API uses historical weather data stored in `weather.json` for countries including:
- England (London)
- France (Paris)
- Germany (Berlin)
- Italy (Rome)
- Peru (Lima)
- Portugal (Lisbon)
- Spain (Seville)

Each location includes monthly temperature data with high and low values in Fahrenheit.

### 🔧 Development

#### Adding New Data

To add new countries, cities, or weather data:

1. Edit the `weather.json` file
2. Follow the existing JSON structure:
   ```json
   {
     "CountryName": {
       "CityName": {
         "MonthName": {"high": 75, "low": 60}
       }
     }
   }
   ```

#### Environment Variables

The application can be configured using environment variables:
- `HOST`: Server host (default: 0.0.0.0)
- `PORT`: Server port (default: 8000)

### 🐛 Troubleshooting

#### Common Issues

1. **Port already in use**: Change the port number in the uvicorn command
2. **Module not found**: Ensure all dependencies are installed with `pip install -r requirements.txt`
3. **Permission denied**: Check file permissions or run with appropriate privileges

#### Debug Mode

To enable debug mode with auto-reload:
```bash
uvicorn main:app --reload --log-level debug
```

### 🔗 Additional Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Uvicorn Documentation](https://www.uvicorn.org/)
- [Pytest Documentation](https://docs.pytest.org/)

---

# Legal Notices

Microsoft and any contributors grant you a license to the Microsoft documentation and other content
in this repository under the [Creative Commons Attribution 4.0 International Public License](https://creativecommons.org/licenses/by/4.0/legalcode),
see the [LICENSE](LICENSE) file, and grant you a license to any code in the repository under the [MIT License](https://opensource.org/licenses/MIT), see the
[LICENSE-CODE](LICENSE-CODE) file.

Microsoft, Windows, Microsoft Azure and/or other Microsoft products and services referenced in the documentation
may be either trademarks or registered trademarks of Microsoft in the United States and/or other countries.
The licenses for this project do not grant you rights to use any Microsoft names, logos, or trademarks.
Microsoft's general trademark guidelines can be found at http://go.microsoft.com/fwlink/?LinkID=254653.

Privacy information can be found at https://privacy.microsoft.com/en-us/

Microsoft and any contributors reserve all other rights, whether under their respective copyrights, patents,
or trademarks, whether by implication, estoppel or otherwise.
