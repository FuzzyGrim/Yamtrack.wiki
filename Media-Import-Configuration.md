Most media import sources can be used directly by entering your username or importing via CSV without any additional configuration. This guide covers only those services that may require special setup for certain scenarios.

## Trakt

### Public Profile Import

If you have a public Trakt profile, you can import your media by simply entering your public username.

**Optional Configuration:**

| Environment Variable | Description |
| -------------------- | ----------- |
| `TRAKT_API` | Your Trakt Client ID. A default value is provided, but you may want to use your own if you encounter rate limit issues. |

### Private Profile Import (OAuth)

For private Trakt profiles, you'll need to set up OAuth authentication:

1. Create a Trakt application at [Trakt API Apps](https://trakt.tv/oauth/applications)
2. Set the **Redirect URI** to: `https://your_domain.com/import/trakt/private`
3. Configure the following environment variables:

| Environment Variable | Description |
| -------------------- | ----------- |
| `TRAKT_API` | Your Trakt Client ID |
| `TRAKT_API_SECRET` | Your Trakt Client Secret |

---

## Simkl

### Configuration

| Environment Variable | Description |
| -------------------- | ----------- |
| `SIMKL_ID` | Simkl API key for importing media. A default key is provided, but you can obtain your own at [Simkl Developer](https://simkl.com/settings/developer/). |
| `SIMKL_SECRET` | Simkl API secret for importing media. A default secret is provided, but you can obtain your own at [Simkl Developer](https://simkl.com/settings/developer/). |

---

## AniList

### Public Profile Import

If you have a public AniList profile, you can import your media by simply entering your username.

### Private Profile Import (OAuth)

For private AniList profiles, you'll need to set up OAuth authentication:

1. Go to https://anilist.co/settings/developer and create a new application
2. Set the **Redirect URI** to: `https://your_domain.com/import/anilist/private`
3. Configure the following environment variables:

| Environment Variable | Description |
| -------------------- | ----------- |
| `ANILIST_ID` | Your AniList Client ID |
| `ANILIST_SECRET` | Your AniList Client Secret |


## Steam

### Configuration

Steam import requires a Steam API key and your Steam ID 64.

1. Get your Steam API key at https://steamcommunity.com/dev/apikey
2. Configure the following environment variable:

| Environment Variable | Description |
| -------------------- | ----------- |
| `STEAM_API_KEY` | Your Steam API key |

### Import Requirements

- **Steam ID 64**: Instead of your Steam username, you must provide your Steam ID 64. You can find it on your Steam account details page under your username.
- **Profile Visibility**: Your Steam profile must be public if the API key you are using is not linked to the Steam ID you are requesting.

