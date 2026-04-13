# 1. Build Stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy csproj and restore as distinct layers
COPY ["TestApi.csproj", "./"]
RUN dotnet restore "./TestApi.csproj"

# Copy everything else and build
COPY . .
RUN dotnet publish "TestApi.csproj" -c Release -o /app/publish /p:UseAppHost=false

# 2. Runtime Stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app

# Expose port 8080 and tell ASP.NET to listen on it
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080

# Copy the published app from the build stage
COPY --from=build /app/publish .

# Run the application
ENTRYPOINT ["dotnet", "TestApi.dll"]