Welcome to the iNDS-Theme wiki!

Currently, the website is setup to run a cronjob every hour that executes the following script.

```bash
#!/bin/bash

export PATH=$PATH:/usr/sbin:/sbin:/usr/local/sbin:/usr/local/bin

cd /var/www-inds
export JEKYLL_GITHUB_TOKEN=<MY GITHUB ACCESS TOKEN WITH PUBLIC REPO ACCESS>
./gensite.sh
```