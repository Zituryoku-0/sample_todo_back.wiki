***
1. postgresqlに接続する

`docker exec -it sample_todo_postgres \
  psql -U postgres -d sample_todo`

***
2. テーブルの一覧を確認する

`\dt`


***

3. user_infoテーブルを確認する

`SELECT * FROM users;`  