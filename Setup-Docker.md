# Setup
1. Pull the main branch.
2. Follow the [[User Secrets Set up|User Secrets Set up]]
3. Start your Docker App

4. Navigate to the project and write: 
```powershell
docker compose up
```

5. Open your Azure Data studio and connect to the following: 
> - Connection Type: Microsoft sql server
> - Server: 127.0.0.1
> - Auth type: SQL login
> - User name: sa
> - Password: Your Password

6. Open your localhost:8080

From now on you just have to start the container in your docker desktop app and then open your localhost. 