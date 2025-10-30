トラブル

1. Error: Cannot find module 'express'
cd docker-express
docker compose up
で、
Error: Cannot find module 'express'

→composeファイルに以下を追加
```
volumes: 
  - ./node:/usr/src/app
  # Anonymous volume:
  - /usr/src/app/node_modules
```
https://stackoverflow.com/questions/69044389/cannot-find-module-express-docker-compose-nodejs-service

参考
・Dockerがわからない人へ。これ1本で0から学べる丁寧なDocker入門
https://qiita.com/Sicut_study/items/4f301d000ecee98e78c9#2-docker%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%97%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86