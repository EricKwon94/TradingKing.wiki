# EF Core Migration (.NET CLI)
### Server 폴더에서

dotnet ef migrations add NAME -p ./Infrastructure -s ./Host

dotnet ef database update -p ./Infrastructure -s ./Host --connection 'YOUR_CONNECTION_STRING'

dotnet ef migrations remove

# USER-SECRETS
{
  "ISS_KEY": "JWT_ISS_KEY",
  "ConnectionStrings": {
    "TradingKing": "Server=(localdb)\\MSSQLLocalDB;Database=TradingKing;"
  }
}