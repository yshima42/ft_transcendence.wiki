## AWS のsetup (AWSコンソールでの操作)

参考サイト  
[AWS の開発環境を設定する方法 \| はじめに](https://aws.amazon.com/jp/getting-started/guides/setup-environment/)  

## ECSへのデプロイ (ターミナルでの操作)

基本的には、`docker compose up`するだけで、全部勝手にやってくれる！  
今回は、独自のdocker imageを使うため、ecr を使用する。

参考サイト  
[docker\-compose\.ymlを全自動でAWS ECSにデプロイ](https://zenn.dev/thr3a/articles/b71b16c88387d2)  
[Docker composeとAWS\(ECR/ECS\)デプロイ](https://zenn.dev/soreiyu/articles/29fe1cacc071bd)  
[docker\-compose\.ymlを使ったAWS ECS\+Fargate構築・デプロイ \- Qiita](https://qiita.com/morita-toyscreation/items/e30cd35133f0b3f81452)  

公式サイト  
[Deploy applications on Amazon ECS using Docker Compose \| Containers](https://aws.amazon.com/jp/blogs/containers/deploy-applications-on-amazon-ecs-using-docker-compose/)  
[ECS での Docker コンテナーのデプロイ \| Docker ドキュメント](https://matsuand.github.io/docs.docker.jp.onthefly/cloud/ecs-integration/)  
[Using Amazon ECR with the AWS CLI \- Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html)

## カスタムドメインを取得。(AWSコンソールでの操作)

このままだと、勝手に決められたドメインなので、ドメインを取得。

参考サイト  
[【初心者向け】AWSでドメイン名を取得する方法！Route53使用 \- ひよわさんでもエンジニア](https://hiyowa-na-engineer.com/aws-get-domain/)  
[ AWS画像付き解説】HTTPリクエストをHTTPSにリダイレクトする方法 続きを見る](https://hiyowa-na-engineer.com/aws-wordpress-how-to-alb/#Route53)  
[Route53\+ACM\+ALB\+EC2でHTTPS接続するまで \- Qiita](https://qiita.com/m-kazu/items/aa44789f9183f5a61104)

公式サイト  
[新しいドメインの登録 \- Amazon Route 53](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/domain-register.html)  

## SSL証明書を取得。(AWSコンソールでの操作)

おそらく、Cookie オプションの`secure: true` により、ログインしても、Cookie にセットされてなかった。  
https 接続するため、SSL証明書を取得して、取得したカスタムドメインに紐づける。  

参考サイト  
[ACMでSSL証明書を発行してみた](https://zenn.dev/mn87/articles/90609fffd8c634)  
[CookieのSameSite属性とSecure属性について \- PREVENT Engineer Blog](https://blog.prevent.co.jp/entry/2022/05/20/094427)

公式サイト  
[パブリック証明書をリクエストする \- AWS Certificate Manager](https://docs.aws.amazon.com/ja_jp/acm/latest/userguide/gs-acm-request-public.html)

## https 接続にする。(このgitリポジトリでの操作)

docker-compose.yml に、https 接続用の設定を追加。  
また、公式記載のコードだけでは、アクセスできなかったため、以下のissue を参考に、コードを追加。  
`docker compose up`で、ecs をアップデート。
route53 で、カスタムドメインとロードバランサーのドメインを紐づけるレコードを追加。(AWSコンソールでの操作)  
https 接続できて、Cookie にセットできた！  

参考サイト  
[ECS での Docker コンテナーのデプロイ \| Docker ドキュメント](https://matsuand.github.io/docs.docker.jp.onthefly/cloud/ecs-integration/#setting-ssl-termination-by-load-balancer)  
[Docker\-ECS load balancer, HTTPS and routing · Issue \#1472 · docker/compose\-cli](https://github.com/docker/compose-cli/issues/1472)

## 自動デプロイ (このgitリポジトリでの操作)

### docker compose up を使うやり方

docker compose up でアップデートできる。  
docker image のtag を変える必要がある。

参考サイト  
[ECS での Docker コンテナーのデプロイ \| Docker ドキュメント](https://matsuand.github.io/docs.docker.jp.onthefly/cloud/ecs-integration/#rolling-update)  
[amazon web services \- Deploy with Docker Compose on AWS ECS with GitHub Actions \- Stack Overflow](https://stackoverflow.com/questions/70068821/deploy-with-docker-compose-on-aws-ecs-with-github-actions)  
[compose\-cli/INSTALL\.md at main · docker/compose\-cli](https://github.com/docker/compose-cli/blob/main/INSTALL.md#ubuntu-linux-installation)  
[amazon web services \- Passing environment variables to \`docker\-compose\` when using ecs context \- Stack Overflow](https://stackoverflow.com/questions/67813708/passing-environment-variables-to-docker-compose-when-using-ecs-context)

### Deploy ECS 用のテンプレートを使うやり方 (プルリク#8)

github actionsの、Deploy ECS 用のテンプレートを使う。  
このままでは、タスク定義ファイルを自分で用意する必要があるが、  
amazon-ecs-deploy-task-definition のREADME を参考に、ダウンロードして使う。

参考サイト  
[Amazon Elastic Container Serviceへのデプロイ \- GitHub Docs](https://docs.github.com/ja/actions/deployment/deploying-to-your-cloud-provider/deploying-to-amazon-elastic-container-service)  
[aws\-actions/amazon\-ecs\-deploy\-task\-definition: Registers an Amazon ECS task definition and deploys it to an ECS service\.](https://github.com/aws-actions/amazon-ecs-deploy-task-definition)  
[リポジトリにタスク定義ファイルを含めずにGitHub ActionsでECSにデプロイする方法｜スクショはつらいよ](https://chariosan.com/2021/07/19/githubactions_ecs_deploy_taskdef/)

### ecs コマンドを使うやり方

1. docker image を更新して、タグ付きでECR にpush。
2. `aws ecs describe-task-definition --task-definition タスク名 --query taskDefinition > task-definition.json`で、既存のタスク定義ファイルを取得。
3. task-definition.jsonから、不必要なkey を消して、コンテナのimage を、push したdocker image にする。
4. `aws ecs register-task-definition --cli-input-json file://task-definition.json`でタスク登録。
5. `aws ecs update-service --cluster クラスター名 --service サービス名 --task-definition 4で出力されたタスク名`でサービス更新。

参考サイト  
[aws ecs register\-task\-definition \-\-cli\-input\-json file:///tmp/taskdef\.json](https://dev.classmethod.jp/articles/ecs-fargate-service-update-sh/)  
[aws\-cliでECSのTaskDefinitionとServiceを更新する \- チラシ裏日記上等！！新館](https://www.chirashiura.com/entry/2019/03/10/221522)  
[GitHub Actions を利用して ECS on Fargate にデプロイ \- Qiita](https://qiita.com/leomaro7/items/54aade9de49b3f0efb42)

## デプロイ失敗

### マイグレーションファイルの作り直し

オンラインステータス削除した際、volume はそのままなのに、マイグレーションファイルを作り直してしまったことで、prisma P3009 エラー発生。  
デプロイ後は、マイグレーションファイルは足していくべき。

参考サイト  
[Prisma Migrate in development and production](https://www.prisma.io/docs/concepts/components/prisma-migrate/migrate-development-production)  
[Deploying database changes with Prisma Migrate](https://www.prisma.io/docs/guides/deployment/deploy-database-changes-with-prisma-migrate)  
[Prisma error message reference \(Reference\)](https://www.prisma.io/docs/reference/api-reference/error-reference#p3009)

## その他 やったこと (このgitリポジトリでの操作)

### 環境変数 整理

適切な値を使うようにした。(udemy など)  
localhost をハードコーティングしてる箇所を環境変数を使うようにした。

### frontend もbuild して、nginx を使うようにした

参考サイト  
[Vue\.js アプリケーションを Docker 化する — Vue\.js](https://jp.vuejs.org/v2/cookbook/dockerize-vuejs-app.html)  
[静的サイトのデプロイ \| Vite](https://ja.vitejs.dev/guide/static-deploy.html)  
[Node\.js Web アプリケーションを Docker 化する \| Node\.js](https://nodejs.org/ja/docs/guides/nodejs-docker-webapp/)  

### :3000がurl に現れないようにした

localhost/api にアクセスした際、nginx でhttp://backend:3000 に飛ばすようにした。  
websocket の場合、uri が/socket.io/ になるっぽい。  

参考サイト  
[Vite\+FastAPI\+NGINX\+Dockerの環境構築 \- Qiita](https://qiita.com/gaitou2048/items/4c187ff3ed60de1cb366)  
[nginxのproxy\_passでハマった \- Qiita](https://qiita.com/master-of-sugar/items/6dc7c03a1f600c1ec24a)  
[Behind a reverse proxy \| Socket\.IO](https://socket.io/docs/v3/reverse-proxy/)

### wait-for~.sh を使わずに、Docker のhealthcheck で依存サービスの起動を待つようにした。

参考サイト  
[docker\-compose\-healthcheck/README\_JP\.md at master · peter\-evans/docker\-compose\-healthcheck](https://github.com/peter-evans/docker-compose-healthcheck/blob/master/README_JP.md)
[health check \- Safe ways to specify postgres parameters for healthchecks in docker compose \- Stack Overflow](https://stackoverflow.com/questions/65115627/safe-ways-to-specify-postgres-parameters-for-healthchecks-in-docker-compose)  
[postgresql \- postgres with docker compose gives FATAL: role "root" does not exist error \- Stack Overflow](https://stackoverflow.com/questions/60193781/postgres-with-docker-compose-gives-fatal-role-root-does-not-exist-error)

### compose, environment ではなく、secrets を使うようにした。

参考サイト  
[Docker Composeの環境変数ではなくsecretsで秘密情報を扱う \- Qiita](https://qiita.com/myabu/items/89797cddfa7225ff2b5d)  
[postgres \- Official Image \| Docker Hub](https://hub.docker.com/_/postgres)