Installation is extremely simple for those running Discourse in a docker container.

1. Run `sudo nano /var/discourse/containers/app.yml`
2. You should see something along the lines of:
```
hooks:
    after_code:
        - exec:
            cd: "$home/plugins"
            cmd:
                - git clone https://github.com/discourse/docker_manager.git
```
Below the docker_manager repo, add this line:\n
`- git clone https://github.com/joshrblx/discourse-roblox-openid-connect.git`
3. Rebuild your Discourse instance (`/var/discourse/launcher rebuild app`)
4. The plugin should appear on your Discourse plugins page in the admin panel