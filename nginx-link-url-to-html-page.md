config 파일에서 설정하면 된다. 

server directive 안에 location directive 에 생성해서 적어주면 된다. 
```
    server {
        ...        

        location /tmp {
            index index2.html;
            alias /static;
        }
```

localhost:80/tmp 로 접속하게 되면 `/static/index2.html` page 가 로드 된다.