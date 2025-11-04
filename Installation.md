<a name="installation"></a>
## Installation

1. Clone the project
```sh
git clone git:github.com@lypitech/area.git area
```

2. Go in the cloned project
```sh
cd area/
```

> [!IMPORTANT]
> *Before running the project, setup the `.env` files

3. Setting up the `environment files`
First, the backend `environment file at`.
You can find the `.env.local.sample` at `backend/.env.local.sample`.

Rename the `.env.local.sample` to `.env.local`, Then fill the different environment variable with yours.
```env
TWITCH_CLIENT_ID=// The client ID of your Twitch Developer Application
TWITCH_CLIENT_SECRET=// The client secret of your Twitch Developer Application
DISCORD_APP_ID=// The unique application ID of your Discord bot
DISCORD_APP_PUBLIC_KEY=// The public key of your Discord bot
DISCORD_BOT_TOKEN=// The bot token used to authenticate your Discord bot
NGROK_AUTHTOKEN=// The authtoken from your Ngrok account
JWT_ACCESS_SECRET=// A long random string used to sign and verify short-lived access tokens
JWT_REFRESH_SECRET=// A long random string used to sign and verify refresh tokens
JWT_ACCESS_EXPIRES=15m
JWT_REFRESH_EXPIRES=7d
GITHUB_CLIENT_ID=// The client ID of your GitHub OAuth app (one that works with your web)
GITHUB_CLIENT_SECRET=// The client secret of your GitHub OAuth app (one that works with your web)
GITHUB_MOBILE_CLIENT_ID=// The client ID of your GitHub OAuth app (one that works with your mobile app)
GITHUB_MOBILE_CLIENT_SECRET=// The client secret of your GitHub app (one that works with your mobile app)
PORT=8080 // The port you want the app to listen on (fallback on 8080)

```

4. Run the project
```sh
docker-compose up --build
```

> [!CAUTION]
> You must have [Docker](https://www.docker.com/) installed on your machine.

Now the API is exposed on port `8080`, website is exposed on port `8081` and APK installation file can be found at route `/client.apk`.
