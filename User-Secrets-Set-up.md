Run the following in the Presentation project: 
Remember to fill in your own API key and Password. 

```powershell
dotnet user-secrets init
dotnet user-secrets set "OpenAIServiceOptions:ApiKey" “[YOUR_API_KEY]”
```
```powershell
$password = “[YOUR_PASSWORD]”
dotnet user-secrets set “DBPasswords:Bachelor” "$password”
```
```powershell
$connectionString = "Server=127.0.0.1;Database=Bachelor;User Id=sa;Password=[YOUR_PASSWORD]”
dotnet user-secrets set "ConnectionStrings:Bachelor” "$connectionString"
```