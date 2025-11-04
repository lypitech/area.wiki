## Overview

The goal of this project is to discover, as a whole, the software platform that you have chosen
through the creation of a business application.

To do this, you must implement a software suite that functions similar to that of
[IFTTT](https://ifttt.com/) and/or [Zapier](https://zapier.com/).

This software suite will be broken into three parts:
- An **application server** to implement all the features listed below
  *(see [Features](#project-features))*
- A **web client** to use the application from your browser by querying the **application server**
- A **mobile client** to use the application from your phone by querying the **application server**

The purpose of the application being to interconnect **services** between them (Outlook, Google, 
OneDrive, X (formerly Twitter), etc).

<ins>AREA example (Action/REAction):</ins>
- Gmail / Microsoft OneDrive
  - **Action:** A received email containing an attachment
  - **REAction:** The attachment is stored in a directory in OneDrive
- GitHub / Microsoft Teams
  - **Action:** An issue is created on a Git (GitHub) repository
  - **REAction:** A message is sent on Microsoft Teams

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

<a name="project-features"></a>
## Features

The application will offer the following functionalities:
- The user registers on the application in order to obtain an account
- The registered user then confirms their enrollment on the application before being able to use it
  (see Authentication/Identification)
- The application then asks the authenticated user to subscribe to **Services**
- Each **service** offers the following components:
  - type **Action**
  - type **REAction**
- The authenticated user composes **AREA** by interconnecting an **Action** to a **REAction**
  previously configured *(see [Overview](#overview))*
- The application triggers **AREA** automatically thanks to **hooks**

<a name="team"></a>
## Team

| <img src="https://avatars.githubusercontent.com/u/123988037?v=4" width=92>                                                       | <img src="https://avatars.githubusercontent.com/u/146085057?v=4" width=92>                                                         | <img src="https://avatars.githubusercontent.com/u/146708962?v=4" width=92>                                                                      | <img src="https://avatars.githubusercontent.com/u/146066700?v=4" width=92>                                           | <img src="https://avatars.githubusercontent.com/u/146707823?v=4" width=92>                                        |
|----------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| [**Lysandre BOURSETTE**](https://github.com/shuvlyy)<br/>[lysandre.boursette@epitech.eu]("mailto:lysandre.boursette@epitech.eu") | [**Pierre MARGUERIE**](https://github.com/PierreMarguerie)<br/>[pierre.marguerie@epitech.eu]("mailto:pierre.marguerie@epitech.eu") | [**Esteban BOUYAULT-YVANEZ**](https://github.com/Babouye)<br/>[esteban.bouyault-yvanez@epitech.eu]("mailto:esteban.bouyault-yvanez@epitech.eu") | [**Timéo TREGAROT**](https://github.com/timeotr)<br/>[timeo.tregarot@epitech.eu]("mailto:timeo.tregarot@epitech.eu") | [**Arthur DRAHY**](https://github.com/tuturicide)<br/>[arthur.drahy@epitech.eu]("mailto:arthur.drahy@epitech.eu") |
