
← [[Home]]

# Twitch Service

This page describes how to use the **Twitch Service** in the application.  
It explains **where to find the required information** for proper setup and **how to create _trigger_ elements** linked to this service.

---

## Setup

First, you need to create two Twitch OAuth applications via this [link](https://dev.twitch.tv/console/apps/create), with these parameters:
- Authorization callback URL
  - For mobile: Could not test because we don't have HTTPS protocol for mobile. If Twitch somewhen changes their mind, you can set `fr.lypitech.area://oauth-callback/twitch`.
  - For web: `http://localhost:8081/callback`

> [!CAUTION]
> For the web redirection URL, make sure you match the port the web listens to, otherwise the redirection will fail.

- Category: Website Integration
- Client Type: Confidential

Hit "Create".

Now click `Manage` button on your freshly new created application.

You now have the Client ID. For the Client Secret, just generate one and keep it safely stored somewhere. You can now use both in the environment variables!

---

## Overview

The **Twitch Service** allows connecting a Twitch account to the platform in order to trigger automations (Areas) when certain events occur, such as:

- **start a stream** on a channel 
- **be followed** on your channel
-  **promote someone moderator** on your channel
- etc...

The backend automatically creates and manages **Twitch webhooks** that send these events to the platform, if you want to know more about what you can do with Twitch webhooks you can watch the about.json at the url http://localhost/about.json or the supported events part

---

## Twitch Trigger Structure

### Example

```json
{
  "service_name": "twitch",
  "name": "twitch_stream_online",
  "description": "Notify when streamer goes live",
  "trigger_type": "webhook",
  "input": {
    "event": "stream.online"
  }
}
```

### Input Fields

| Field | Type | Required | Description |
|--------|------|-----------|-------------|
| `event` | `string` | ❌ *(default: "stream.online")* | The type of Twitch event to listen for. |

> [!IMPORTANT]
> If `event` is not provided or invalid, it will automatically default to `"stream.online"`.

---

### Supported Events

| Event | Description |
|--------|-------------|
| `stream.online` | Triggered when the streamer goes live. |
| `stream.offline` | Triggered when the streamer ends the stream. |
| `channel.update` | Triggered when the channel information (title, category, tags, etc.) is updated. |
| `channel.subscribe` | Triggered when a user subscribes to the channel. |
| `channel.subscription.end` | Triggered when a user's subscription ends or is canceled. |
| `channel.subscription.gift` | Triggered when a viewer gifts a subscription to another user. |
| `channel.subscription.message` | Triggered when a subscriber shares a resubscription message in chat. |
| `channel.channel_points_custom_reward.add` | Triggered when a new custom channel point reward is added. |
| `channel.channel_points_custom_reward.update` | Triggered when a custom channel point reward is updated. |
| `channel.channel_points_custom_reward.remove` | Triggered when a custom channel point reward is removed. |
| `channel.channel_points_custom_reward_redemption.add` | Triggered when a viewer redeems a custom channel point reward. |
| `channel.channel_points_custom_reward_redemption.update` | Triggered when a reward redemption’s status is updated (e.g., fulfilled, canceled). |
| `channel.poll.begin` | Triggered when a new viewer poll begins. |
| `channel.poll.progress` | Triggered as a poll receives votes and updates progress. |
| `channel.poll.end` | Triggered when a poll ends and results are finalized. |
| `channel.prediction.begin` | Triggered when a prediction is created. |
| `channel.prediction.progress` | Triggered when viewers vote on an ongoing prediction. |
| `channel.prediction.lock` | Triggered when a prediction is locked (no more votes allowed). |
| `channel.prediction.end` | Triggered when a prediction ends and an outcome is chosen. |
| `channel.moderator.add` | Triggered when a user is added as a moderator. |
| `channel.moderator.remove` | Triggered when a moderator is removed from the channel. |

---

## Authentication

The Twitch Service uses an **access token** to communicate with the Twitch API.  
Two authentication methods are supported:

### 1. User OAuth Token

Created when the user connects their Twitch account via OAuth.  
Stored in the `Oauth` collection with the fields:

```json
{  
	"service_name":  "twitch",
	"token":  "xxxxx",
	"refresh_token":  "xxxxx",
	"token_type":  "bearer",
	"meta":  {
		"twitch_user_id":  "12345678",
		"twitch_login":  "streamer_name",
		"twitch_display_name":  "StreamerName",
		"profile_image_url":  "https://..."
	}
}
```

### 2. App Token

Generated automatically by the backend via the `client_credentials` flow.  
This token is required to **create** and **manage** all EventSub subscriptions on Twitch’s API.  
Some events (like `stream.online`) only require this App Token.

> [!WARNING]  
If no token is available, webhook creation will fail with a **`401 Unauthorized`** error.

---

## Webhook Creation

When a **Twitch trigger** is created, the backend performs the following steps:

1.    Retrieves:
    
		 - the **user’s Twitch OAuth token** (if needed),
        
	   - and the **App Token** (always required to register the subscription).
2. Sends a request to the Twitch API:

   ```
   POST https://api.twitch.tv/helix/eventsub/subscriptions
   ```
3. Registers a webhook with this structure:

   ```json
	{
		"type": "stream.online",
		"version": "1",
		"condition": { "broadcaster_user_id": "12345678" },
		"transport": {
		  "method": "webhook",
		  "callback": "https://your-app/hooks/twitch/{actionId}?token={secret}",
		  "secret": "{secret}"
		 }
	}
   ```
4. Cleans up existing subscriptions of the same type to avoid duplication.

---

## Webhook Deletion

When a Twitch trigger is deleted or recreated, the backend **automatically removes old subscriptions**:

```
DELETE https://api.twitch.tv/helix/eventsub/subscriptions?id={subscription_id}
```

This prevents reaching Twitch’s limit for “maximum subscriptions per broadcaster”.

---

## Example Webhook Payload

When GitHub sends an event to the webhook, the backend receives and forwards it in the following format:

```json
{
  "subscription": {
    "id": "abcd1234",
    "type": "stream.online",
    "version": "1",
    "status": "enabled",
    "created_at": "2025-10-30T12:00:00Z"
  },
  "event": {
    "id": "efgh5678",
    "broadcaster_user_id": "12345678",
    "broadcaster_user_name": "StreamerName",
    "broadcaster_user_login": "streamername",
    "type": "live",
    "started_at": "2025-10-30T12:00:00Z"
  }
}
```

This payload is then used by the **Response Service** to execute the corresponding Area.

## Summary

| Key Element | Description |
|--------------|-------------|
| **Service key** | `twitch:webhook` |
| **Supported triggers** | All Twitch EventSub events listed above |
| **Authentication** | App Token (client credentials) + User OAuth |
| **Required inputs** | `event` |
| **Webhook method** | `POST /hooks/twitch/{actionId}?token={secret}` |promouvoir
| **Webhook deletion** | `Automatic via Twitch API` |
| **Output payload** | Full Twitch EventSub payload |
---

