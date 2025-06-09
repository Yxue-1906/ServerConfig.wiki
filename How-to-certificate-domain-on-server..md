## About `acem.sh`
[acme.sh](https://acme.sh) is an ACME client fully written in Shell. We can use it to issue a cert for domain.

## Install `acme.sh`
ref: https://github.com/acmesh-official/acme.sh/wiki/How-to-install
basically, we can install it using, I recommend install it with root.
``` sh
curl https://get.acme.sh | sudo sh -s email=na@na.shi
```

## issue cert using Cloudflare
1. create an api token on cloudflare
   top right corner > API Tokens > Create Tokens
2. create custom token
3. set all fields as follows
![image](https://github.com/user-attachments/assets/b368f1d9-6646-40df-8db1-e387e92705f6)
4. copy created token, issue cert with below script
```sh
export CF_Token="sdfsdfsdfljlbjkljlkjsdfoiwje"

export CF_Email="xxxx@sss.com"

acme.sh  --issue  -d example.com  --dns dns_cf
```
5. copy cert to dest with script belwo
```sh
acme.sh --install-cert -d <mydomain.com> \
--cert-file /etc/nginx/certs/mydomain.com/cert \
--key-file /etc/nginx/certs/mydomain.com/key \
--fullchain-file /etc/nginx/certs/mydomain.com/fullchain
```
note that only fullchain and key matter. make sure there are put on correct location.
