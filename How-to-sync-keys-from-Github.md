## Background
One can obtain a Github user's keys from `https://github.com/<user>.keys`, so you can easily sync keys from Github to your severs.

## Howto
add below script to your user crontab, make sure curl installed and *replace* `<user>` to your 
```shell
"$(command -v bash)" -c 'KEYS=$(curl https://github.com/<user>.keys); if [ -n "$KEYS" ]; then mkdir -p ~/.ssh; printf "\%s" "$KEYS" > ~/.ssh/authorized_keys; fi'
```

> Note: backslash before percentage is required, because '\' has special meaning in crontab syntax. 
> see: https://serverfault.com/questions/546342/crontab-maximum-command-length