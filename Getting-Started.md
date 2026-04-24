Welcome to the API2 Wiki.

Pull the repo 'API2', it comes with boilerplate docker config to run it in docker compose.
 
Here are the instructions for setting up your instance, 

Required secrets/ Folder
Create a local folder named secrets in the project root:

```mkdir -p secrets```

Add these files inside secrets/:

* application_default_credentials.json
* cloak_key

Expected structure:
```
secrets/
  application_default_credentials.json
  cloak_key
```
These are mounted into the API container as:

/app/secrets/application_default_credentials.json
/app/secrets/cloak_key

And referenced by environment values:
```
GCP_CREDENTIALS=./secrets/application_default_credentials.json (in .env)
CLOAK_KEY=./secrets/cloak_key (in .env)
```

NOTE: The cloak_key file should contain a random string used for encryption. You can generate one with:

```openssl rand -base64 32 > secrets/cloak_key```

NOTE: The application_default_credentials.json file should contain your GCP service account credentials in JSON format.

NOTE: For production environments, consider using a secure secrets management solution instead of local files.

Start
```
docker compose pull api
docker compose up -d
```

View logs:

```
docker compose logs -f api
```

Update or Rollback

Deploy a newer release:
```
export API_IMAGE=api2studio/canopus-api:1.0.1
docker compose pull
docker compose up -d
```

Rollback by setting API_IMAGE back to a previous tag and running the same commands.

Stop

```docker compose down```
