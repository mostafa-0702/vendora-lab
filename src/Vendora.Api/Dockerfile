FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
COPY src/Vendora.Api /src
RUN dotnet publish /src/Vendora.Api.csproj -o /publish

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /publish .
USER $APP_UID
ENTRYPOINT ["dotnet", "Vendora.Api.dll"]