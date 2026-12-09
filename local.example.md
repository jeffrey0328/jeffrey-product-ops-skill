# Machine-local bindings (copy to local.md, git-ignored). One key per fact; playbooks reference keys, never values.

# Cloud provider console and servers
CLOUD_CONSOLE=<provider console URL>
SERVER_PRIMARY=<ssh user@address of the primary server>
SERVER_PRIMARY_IP=<primary public IP>
SERVER_SECONDARY=<ssh user@address of the secondary server, or empty>
SERVER_ACCESS_NOTE=<how bootstrap access works, e.g. web terminal passwordless agent>

# Domain and update site
DOMAIN=<registered domain>
FEED_HOST=<update site hostname>
FEED_URL=<https feed base URL with trailing slash>
SITE_WEBROOT=<absolute path of the app's web root on the server>
SITE_ACME_WEBROOT=<absolute path of the ACME webroot on the server>
SITE_CONFIG_PATH=<absolute path of the nginx site config on the server>

# Automation key and product paths
SSH_KEY=<absolute path to the dedicated passphrase-less private key>
UPDATE_CHANNEL_DIR=<installed app's local state directory holding channel files>
DESKTOP_LOG_DIR=<installed app's log root>
REPO_PATH=<product repo checkout path on this machine>
PUBLISH_LOCAL_SCRIPT=<script name publishing to the local directory feed>
PUBLISH_SITE_SCRIPT=<script name publishing to the site and release host>
RELEASE_REPO=<owner/repo keeping release history>
GITHUB_TOKEN_FILE=<path of the product's release-host token file>
GITHUB_TOKEN_EXPIRES=<YYYY-MM-DD expiry recorded from the token page>
