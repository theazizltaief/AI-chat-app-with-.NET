# ChatAppAI

Une application console de chat utilisant .NET 9 et l'IA (OpenAI).

## Configuration

Cette application utilise les User Secrets pour gérer la clé API.

```powershell
dotnet user-secrets set OpenAIKey "votre-cle-api"
dotnet user-secrets set ModelName "gpt-4o"
```

## Lancement

```powershell
dotnet run
```
