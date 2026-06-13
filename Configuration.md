Create your OAuth2 app on the Roblox creator portal as usual. Make sure to set the redirect URL to:

`https://YOUR_DISCOURSE_INSTANCE.COM/auth/rbxoidc/callback`

Djboy08's README has a repetition of `/auth` - that isn't the endpoint! The correct URL is the one above.

Go to the plugin page and fill in the client ID, secret, etc. There's also some settings you can play around with to force the players username, name, avatar, etc. You can also set an option to force emails as `user_ROBLOXID` if you don't intend to use SMTP.

For the binds, you must have a Roblox OpenCloud API key with the `groups:read` permission. You can, again, paste this into your settings page of the plugin.

**MAKE SURE YOUR ROBLOX OAUTH2 APP HAS THE `openid` AND `profile` SCOPES ENABLED!**