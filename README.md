
## Watch the Tutorial for docker-compose install:
[https://m.youtube.com/watch?v=A6CjAmJOWvA&t=5s](https://m.youtube.com/watch?v=A6CjAmJOWvA&t=5s)

## Warning
If you are upgrading from Postiz old version, please make sure you update your docker compose, you can read more here:
https://docs.postiz.com/installation/migration

### Configuration uses environment variables

The docker containers for Postiz are entirely configured with environment variables.

- **Option A** - environment variables in your `docker-compose.yml` file
- **Option B** - environment variables in a `postiz.env` file mounted in `/config` for the Postiz container only
- **Option C** - environment variables in a `.env` file next to your `docker-compose.yml` file (not recommended).

... or a mixture of the above options!

There is a [configuration reference](https://docs.postiz.com/configuration/reference) page with a list
of configuration settings.

Setup:
```
git clone https://github.com/gitroomhq/postiz-docker-compose
```

Before the first start, copy `postiz.env.example` to the ignored `postiz.env`
and set `JWT_SECRET` to a unique, cryptographically random value. Keep this
value unchanged and include `postiz.env` in private backups; it is covered by
the workspace migration bundle's existing secret export.

For setup on localhost, put these non-secret Compose overrides in a separate
ignored `.env` file beside `docker-compose.yaml`:

```dotenv
POSTIZ_MAIN_URL=http://localhost:4007
POSTIZ_FRONTEND_URL=http://localhost:4007
POSTIZ_BACKEND_URL=http://localhost:4007/api
```

After creating the owner account, close additional registrations by adding
`POSTIZ_DISABLE_REGISTRATION=true` to `.env` and recreating the Postiz service.
For public operation, change the three URL overrides above to the approved
HTTPS hostname (with `/api` on the backend URL).
Facebook OAuth requires the final public HTTPS URLs and route before connecting
the Page. Starting these local services does not complete that connection.

Then run:
```
docker compose up
```

Wait for it to load:

Open your website on http://localhost:4007
