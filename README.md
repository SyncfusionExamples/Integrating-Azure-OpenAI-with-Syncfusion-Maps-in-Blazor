# Integrating Azure OpenAI with Syncfusion Blazor Maps

## Overview

This sample demonstrates how to integrate Azure OpenAI with the Syncfusion [Blazor Maps](https://www.syncfusion.com/blazor-components/blazor-map) component to create an AI-powered mapping experience. Users can enter location-based queries, and Azure OpenAI generates structured location information that is used to dynamically create markers on the map. The application enhances map exploration by displaying contextual information through customized marker tooltips, making it easier to discover and visualize places directly from natural language input.

## Key Features

- Integrates Azure OpenAI to process user-entered location queries.
- Dynamically generates map marker data from AI-generated responses.
- Displays locations using the Syncfusion Maps component.
- Supports customized marker rendering with detailed location information.
- Provides rich tooltip content for map markers.
- Demonstrates AI-assisted geospatial visualization within a Blazor application.
- Uses structured location results generated from Azure OpenAI responses to populate the marker data source.

## Prerequisites

- Visual Studio 2022 or Visual Studio Code
- .NET SDK compatible with the project's target framework
- Azure OpenAI resource
- Azure OpenAI endpoint URL
- Azure OpenAI API key
- Azure OpenAI deployment/model name

## How to Run the Project

**Visual Studio 2022**

1. Clone or download this repository.
2. Open the `BlazorAISample.sln` solution file.
3. Restore all NuGet packages.
4. Set `BlazorAISample` as the startup project if required.
5. Configure the Azure OpenAI endpoint, API key, and deployment name in the application settings as required by the sample.
6. Build the solution.
7. Run the application using `Ctrl+F5`.
8. Open the local URL displayed by ASP.NET Core after startup.

**Visual Studio Code**

1. Open the repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the directory containing `.csproj` file.
4. Configure the Azure OpenAI endpoint, API key, and deployment name in the application settings as required by the sample.
5. Restore the NuGet packages by running the following command:
   ```bash
   dotnet restore
   ```
6. Build the application by running the following command:
   ```bash
   dotnet build
   ```
7. Run the application by executing the following command:
   ```bash
   dotnet run
   ```

## Project Structure

`Pages/Index.razor` — contains the primary Syncfusion Maps implementation, user input processing, marker generation workflow, and map rendering logic.

`Service/AISampleService.cs` — connects to Azure OpenAI and retrieves AI-generated location data used by the map.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official documentation related to Syncfusion Blazor Maps, visit https://help.syncfusion.com/chart-sdk/blazor/maps/getting-started

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
