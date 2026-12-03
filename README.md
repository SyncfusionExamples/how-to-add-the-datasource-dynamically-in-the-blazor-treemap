# Example of changing the data source dynamically in the Syncfusion Blazor TreeMap component
In this Blazor project, we created a sample to demonstrate how to change the data source dynamically in the Blazor HeatMap.

In this sample project, we have two different lists that are set as an **ObservableCollection** data type with variables _ListOne_ and _ListTwo_ and two buttons **Show List 1** and **Show List 2** for each list to dynamically update the data source of TreeMap. When you click any button, the list will be assigned to the [DataSource](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.TreeMap.SfTreeMap-1.html#Syncfusion_Blazor_TreeMap_SfTreeMap_1_DataSource) property of the TreeMap. When the data source is updated, the TreeMap will be automatically refreshed.


## Prerequisites

* [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or later
* Visual Studio Code (with the C# Dev Kit extension) or Visual Studio 2022 version 17.14 or later

## How to run the project

1. Check out this project to your local machine.
2. Open the project folder in Visual Studio Code.
3. Run `dotnet restore` to restore the required NuGet packages.
4. Run `dotnet run` (or press `F5`) to start the application.
