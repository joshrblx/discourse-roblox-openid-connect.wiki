Create your OAuth2 app on the Roblox creator portal as usual. Make sure to set the redirect URL to:

`https://YOUR_DISCOURSE_INSTANCE.COM/auth/rbxoidc/callback`

Djboy08's README has a repetition of `/auth` - that isn't the endpoint! The correct URL is the one above.

Go to the plugin page and fill in the client ID, secret, etc. There's also some settings you can play around with to force the players username, name, avatar, etc. You can also set an option to force emails as `user_ROBLOXID` if you don't intend to use SMTP.

I plan on converting the binds from Roblox ranks to Discourse groups/titles to the actual instance eventually. However for now, you'll have to edit them in:

`/lib/roblox_openid_connect_authenticator.rb`

I'll 100% convert this to the panel for those who run in Docker and don't want to either have to fork their own repo or manually change this every time you rebuild

**MAKE SURE YOUR ROBLOX OAUTH2 APP HAS THE `openid` AND `profile` SCOPES ENABLED!**