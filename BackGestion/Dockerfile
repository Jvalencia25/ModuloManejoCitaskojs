# Usamos runtime .NET sobre Windows
FROM mcr.microsoft.com/dotnet/aspnet:8.0-windowsservercore-ltsc2022 AS base
WORKDIR /app
EXPOSE 8080

COPY publish/ . 

ENTRYPOINT ["dotnet", "BackGestion.dll"]