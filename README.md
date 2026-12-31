# Openspy Web Backend

This is a .NET 8 project to perform various functions needed by the openspy core, or things which integrate with openspy.

This project should be rearchitected at some point as its roles and responsibilities are wide reaching.

A [docker-compose](/docker-compose.yaml) script and [Dockerfile](/Dockerfile) have been provided for reference on how to run it.

## Plain text passwords
Due to some unfortunate choices by GameSpy, a "client challenge" is used in combination with a server challenge in the GP protocol. The server responds with an expected result, which is calculated using the md5 hash of the plaintext password. At best an unsalted MD5 hash can be used, however at this point in time it is kept plain text due to this reason, and to avoid potential issues with future services which are integrated. A solution being considered is to instead assign the user a password, however its unclear how to get this information to the user, as most games do not expect anything like email verification before being able to use their account. Another idea is "per game" passwords, but in the end they would be plain text (or unsalted MD5) anyways.

## RSA keys and API tokens

The Compose file contains the `APIKeyPrivateKey`, `PresencePreAuthPrivateKey`, and `HTTP_API_KEY` settings. The first two are separate RSA private keys; `HTTP_API_KEY` is an API token used by the SQL seeder. The backend expects each private key as a single-line Base64-encoded DER value.

To generate replacement RSA keys, create PKCS#1 PEM files:

```sh
mkdir -p sql/dev-keys
openssl genrsa -traditional -out sql/dev-keys/http_auth_key.pem 2048
openssl genrsa -traditional -out sql/dev-keys/preauth_key.pem 512
```

Use the Base64 text between each PEM file's header and footer as the matching Compose value. Use 2048 bits for `APIKeyPrivateKey` and 512 bits for `PresencePreAuthPrivateKey` (BF2142 compatibility); do not reuse the same key for both. Restart `core-web` after changing either key. Changing `APIKeyPrivateKey` invalidates API tokens generated with its previous value.

Generate a new seeder token with `POST /api/APIKey/GenerateKey`. The request must include an existing Admin token in the `APIKey` header, and the request body must grant the new token the Admin role so the seeder can call the Game and Group sync endpoints. The PowerShell example below reads the current token from Compose and prints the new token; copy that output into the `HTTP_API_KEY` property in Compose if you want to replace it.

Run this in Windows 10 PowerShell from the backend repository root:

```powershell
$compose = Get-Content ".\docker-compose.yaml" -Raw
$match = [regex]::Match($compose, '(?m)^\s*HTTP_API_KEY:\s*"([^"]+)"\s*$')
if (-not $match.Success) { throw "HTTP_API_KEY was not found in docker-compose.yaml" }
$adminKey = $match.Groups[1].Value

$body = @{ name = "sql-seeder"; roles = @("Admin") } | ConvertTo-Json -Compress
$headers = @{ Accept = "text/plain"; APIKey = $adminKey }
$apiKey = Invoke-RestMethod -Method Post `
	-Uri "http://localhost:8080/api/APIKey/GenerateKey" `
	-Headers $headers `
	-ContentType "application/json" `
	-Body $body

([string]$apiKey).Trim().Trim('"')
```

