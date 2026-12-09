# Planning an MCP Server for a RESTful Weather Application

## 1. Underlying API Selection

The public API selected for this project is the Open-Meteo Weather API, which was previously selected in Module 4. This API provides weather information, including current temperatures, precipitation, wind speeds, and weather forecasts based on geographic coordinates.

Open-Meteo is suitable for MCP integration because it provides structured JSON responses that an AI model can retrieve, interpret, and summarize for users. An AI agent could use this information to provide weather updates, recommend travel preparations, or assist with outdoor activity planning.

The planned RESTful application will follow the principles of resource identification and statelessness. Each resource will be identified through a specific URI, and each request will contain the necessary parameters without relying on previous requests.

### RESTful CRUD Endpoint Mapping

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/weather | Retrieve weather information using latitude and longitude. |
| GET | /api/locations | Retrieve saved weather locations. |
| POST | /api/locations | Create a new saved location. |
| PUT | /api/locations/{id} | Update an existing saved location. |
| DELETE | /api/locations/{id} | Remove a saved location. |

The Open-Meteo API will remain a read-only external data source. Create, update, and delete operations will be handled by the application's local database rather than modifying the public API.

## 2. MCP Capability Mapping

The MCP server will act as a bridge between the AI client and the RESTful weather application. It will expose standardized capabilities that allow the AI model to retrieve weather information and manage saved locations.

### Tools (@mcp.tool)

| Tool | Input Parameters | Return Type |
|---|---|---|
| get_weather | latitude (float), longitude (float) | Dictionary containing weather information |
| get_locations | None | List of saved locations |
| add_location | name (string), latitude (float), longitude (float) | Dictionary containing the created location |
| update_location | location_id (integer), name (string), latitude (float), longitude (float) | Dictionary containing the updated location |
| delete_location | location_id (integer) | String confirming deletion |

Each tool will communicate with its corresponding RESTful endpoint using the appropriate HTTP method.

### Resources (@mcp.resource)

Resources will provide read-only access to information without modifying the underlying database.

- weather://forecast/{latitude}/{longitude} - Retrieves weather information through GET /api/weather.
- weather://locations - Retrieves saved locations through GET /api/locations.

These resource URIs allow the AI client to discover and request specific information using a consistent naming structure.

### Prompts (@mcp.prompt)

The server will provide reusable prompt templates to guide user interactions.

- weather-checkin: Requests location coordinates and guides the AI in summarizing weather conditions.
- save-weather-location: Requests a location name, latitude, and longitude before the AI invokes the add_location tool.
- travel-weather-summary: Guides the AI in retrieving and summarizing weather conditions for a travel destination.

### MCP Protocol and Transport

The MCP server will use JSON-RPC 2.0 to standardize communication between the MCP client and server. Requests will include a method, parameters, and a request identifier to associate responses with their corresponding requests.

Streamable HTTP will serve as the transport mechanism, allowing the MCP client to communicate with the server through a standardized HTTP endpoint.

The planned MCP server endpoint will be:

http://localhost:8000/mcp

This design separates the AI application from the underlying RESTful API while supporting interoperability between independent systems.

## 3. Interaction Data Flow

The MCP server will manage communication between the AI model and the underlying RESTful weather application.

### Communication Sequence

1. The user submits a weather-related request through the MCP Host.
2. The MCP Client identifies the appropriate tool and sends a JSON-RPC request to the MCP Server.
3. The MCP Server validates the input parameters against the tool's defined schema.
4. The server sends an asynchronous HTTP request to the RESTful weather application.
5. The RESTful application retrieves weather information from Open-Meteo or accesses the local database for saved locations.
6. The RESTful application returns a JSON response.
7. The MCP Server validates and formats the response before returning it to the MCP Client.
8. The AI model interprets the results and presents a response to the user.

### Asynchronous HTTP Requests

The MCP server will use the httpx library to perform asynchronous HTTP requests. This allows the server to handle multiple requests without unnecessarily blocking other operations.

### Example Tool Implementation

```python
import httpx
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Weather MCP Server")

BASE_URL = "http://localhost:5000/api"

@mcp.tool()
async def get_weather(latitude: float, longitude: float) -> dict:
    """Retrieve weather information for geographic coordinates."""

    if not -90 <= latitude <= 90:
        raise ValueError("Latitude must be between -90 and 90.")

    if not -180 <= longitude <= 180:
        raise ValueError("Longitude must be between -180 and 180.")

    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            response = await client.get(
                f"{BASE_URL}/weather",
                params={
                    "latitude": latitude,
                    "longitude": longitude
                }
            )

            response.raise_for_status()
            data = response.json()

            if not isinstance(data, dict):
                raise ValueError("Invalid weather response format.")

            return data

    except httpx.HTTPStatusError as exc:
        raise RuntimeError(
            f"Weather API returned HTTP {exc.response.status_code}."
        ) from exc

    except httpx.RequestError as exc:
        raise RuntimeError(
            "Unable to connect to the weather API."
        ) from exc
```

The @mcp.tool() decorator registers the function as an available MCP tool. The function description and parameter type annotations help define its input schema.

### Statelessness and Data Validation

Each tool execution will operate independently using the parameters supplied in the current request. The server will not depend on previous conversations or requests to complete an operation.

JSON-RPC inputs will be validated against the tool schema before downstream REST requests are executed. Additional validation will check coordinate ranges, required fields, and response formats.

Successful JSON responses will be returned through the MCP tool result. If the RESTful API returns an HTTP 500 error, the MCP server will provide a readable error message instead of exposing sensitive internal system details.

## 4. Prompt Context and Parameter Extraction

The MCP server will use prompt templates to guide conversations and collect the information required to execute tools. This process will serve as the equivalent of traditional form handling within an AI interface.

### Parameter Collection and Validation

| Parameter | Validation Requirements |
|---|---|
| Location name | Required, non-empty string with a maximum of 100 characters |
| Latitude | Numeric value between -90 and 90 |
| Longitude | Numeric value between -180 and 180 |
| Location ID | Positive integer associated with an existing saved location |

If a user requests weather information without providing sufficient location details, the AI will request the missing information before invoking the appropriate tool.

### Error Handling

The MCP server will validate all input parameters before communicating with the RESTful API. Invalid or missing parameters will generate descriptive error messages that allow the AI model to request corrections from the user.

Examples of error messages include:

- Latitude must be between -90 and 90.
- Location name cannot be empty.
- The requested location ID does not exist.
- The weather service is temporarily unavailable.

### Resource Safety and Separation of Concerns

The MCP server will maintain a separation between prompts, resources, and tools.

Prompts will provide instructions and collect information without directly modifying application data. Resources will provide read-only access through GET requests. Tools will handle retrieval and state-changing operations through GET, POST, PUT, and DELETE requests.

User confirmation and appropriate authorization will be required before creating, updating, or deleting saved locations. The server will also maintain audit logs containing timestamps, tool names, request identifiers, and operation results without exposing sensitive information.

These measures will help prevent unauthorized modifications, improve accountability, and maintain the integrity of the underlying application.

## 5. Technology Stack

The MCP server will be developed using Python and supporting technologies that enable communication, data validation, and interoperability between independent systems.

| Technology | Purpose |
|---|---|
| Python | Primary programming language for server development. |
| MCP Python SDK (FastMCP) | Creates and manages MCP tools, resources, and prompts. |
| Flask | Provides the underlying RESTful application and CRUD endpoints. |
| HTTPX | Performs asynchronous HTTP requests between the MCP server and RESTful API. |
| Pydantic | Supports input schema definition and data validation. |
| SQLite | Provides persistent storage for saved weather locations. |
| JSON-RPC 2.0 | Standardizes communication between the MCP client and server. |
| Streamable HTTP | Provides the transport mechanism for MCP communication. |
| Open-Meteo API | Supplies external weather and forecast data. |
| MCP Inspector | Tests and validates MCP tools, resources, and prompts. |
| Visual Studio Code | Provides the development environment. |
| Git and GitHub | Supports version control and project documentation. |

These technologies were selected to support asynchronous communication, standardized data exchange, maintainability, and interoperability. The architecture will allow the MCP server and RESTful application to operate independently while communicating through well-defined interfaces.

## 6. Implementation Steps

The MCP server will be developed using the following chronological implementation plan.

### Phase 1: Project Setup and Environment Configuration

- Create a Python virtual environment.
- Install the MCP Python SDK, HTTPX, Flask, and Pydantic.
- Configure the project directory and required dependencies.
- Establish the RESTful API base URL and database configuration.

### Phase 2: RESTful API and Tool Implementation

- Extend the existing RESTful API design to support GET, POST, PUT, and DELETE operations.
- Implement persistent storage for saved weather locations using SQLite.
- Define MCP tools using the @mcp.tool() decorator.
- Implement asynchronous HTTP requests, parameter validation, and error handling.

### Phase 3: Resource Implementation

- Define read-only resources using the @mcp.resource() decorator.
- Establish consistent resource URI structures.
- Implement temporary caching for weather responses to reduce unnecessary API requests.
- Configure cache expiration to prevent outdated weather information from being presented to users.

### Phase 4: Prompt Development

- Create reusable prompt templates using the @mcp.prompt() decorator.
- Define instructions for collecting required parameters.
- Ensure prompts remain separate from data retrieval and modification operations.

### Phase 5: Integration Testing

- Start the RESTful application and MCP server locally.
- Connect to the MCP server using MCP Inspector.
- Test tool discovery, resource discovery, and prompt retrieval.
- Verify all four CRUD operations.
- Test invalid parameters, missing information, nonexistent location IDs, network failures, and HTTP errors.
- Confirm that each tool execution operates independently.

### Phase 6: Deployment and Documentation

- Configure the MCP server to use Streamable HTTP.
- Document tool schemas, resource URIs, prompt templates, and RESTful endpoints.
- Configure authentication, HTTPS, and environment variables for production deployment.
- Review the implementation for security, reliability, and interoperability.
- Maintain project documentation and version control through GitHub.

## Conclusion

The proposed MCP server will extend the RESTful weather application developed during the planning phase of Module 4. By incorporating standardized tools, resources, prompts, and JSON-RPC communication, the design will allow AI models to interact with weather information and manage saved locations through a structured interface.

This architecture demonstrates how MCP can improve interoperability between independent systems while maintaining stateless communication, data validation, security, and separation of concerns.
