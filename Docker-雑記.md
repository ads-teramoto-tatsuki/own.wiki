## Dockerfileを変更しても、反映されない

原因
- docker-compose down&upでは、Dockerfileの変更は反映されないため

対策方法
- docker-compose up --build


## Dockerの共有volumeにアクセスできない

原因
- ボリュームのユーザが統一されていない（作成時はrootだが、DooDのユーザIDは異なるIDになっていた）
- ユーザを統一しても、ファイルにアクセスできない（SELinuxのセキュリティシステムが妨害する）

対策例１
- すべてのコンテナをrootで作成する

対策例２
- volumeの指定時にオプションで"Z"をつける  
  http://docs.docker.jp/engine/userguide/dockervolumes.html#id6
