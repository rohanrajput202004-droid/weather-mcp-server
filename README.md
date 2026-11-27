# Weather MCP Server

A simple MCP (Model Context Protocol) server built with C# and .NET that gives Claude access to live US weather data from the National Weather Service (NWS) API.

## Tools

| Tool | What it does | Input |
|------|--------------|-------|
| `get_alerts` | Returns active weather alerts for a US state | Two-letter state code, e.g. `TX` |
| `get_forecast` | Returns the weather forecast for a location | Latitude and longitude |

> **Note:** The NWS API only covers US locations. Forecasts for other countries will not work.

## Requirements

- [.NET 10 SDK](https://dotnet.microsoft.com/download) or higher
- [Claude Desktop](https://claude.ai/download)

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/rohanrajput202004-droid/weather-mcp-server.git
   cd weather-mcp-server
   ```

2. Build the project:

   ```bash
   dotnet build
   ```

3. Open the Claude Desktop config file:
   - **Windows:** `%AppData%\Claude\claude_desktop_config.json`
   - **Mac:** `~/Library/Application Support/Claude/claude_desktop_config.json`

4. Add the server under `mcpServers` and replace the path with the full path to this project:

   ```json
   {
     "mcpServers": {
       "weather": {
         "command": "dotnet",
         "args": ["run", "--project", "C:/path/to/weather-mcp-server", "--no-build"]
       }
     }
   }
   ```

5. Fully quit Claude Desktop (not just close the window) and open it again.

## Usage

Once connected, ask Claude things like:

- "What are the active weather alerts in Texas?"
- "What's the weather forecast for Sacramento?"

## Project structure

- `Program.cs` - sets up the MCP server with stdio transport
- `WeatherTools.cs` - defines the `get_alerts` and `get_forecast` tools
- `HttpClientExt.cs` - helper for making JSON requests to the NWS API

## Credits

Built by following the official [MCP quickstart guide](https://modelcontextprotocol.io).