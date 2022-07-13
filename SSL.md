# SSL
서버 인증서 관련

## Let's Encrypt X certbot

### nginx
certbot [certonly(인증서만 받고 nginx 설정 변경 안할경우)] --nginx -d [domain.com]
이후 요구사항에 응답.
인증서 위치 `/etc/letsencrypt/live`

nginx에 SSL 인증서 적용
```
server {
 listen 80;
 listen 443 ssl;
 server_name domain.com;

 ssl_certificate /etc/letsencrypt/live/domain.com/fullchain.pem
 ssl_certificate_key /etc/letsencrypt/live/domain.com/privatekey.pem

 location / {
  root /usr/share/nginx/html;
  index index.html index.htm;
 }
}
```
```
# nginx -s reload
```

### Apache

```
certbot --apache
```