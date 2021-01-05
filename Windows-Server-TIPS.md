# Windows Serverに関するTIPS

## Windows Serverにログインしているユーザ一覧を確認する方法

自サーバにてログインユーザを確認する

```cmd
query user
```

リモートサーバに対しても確認できる

```cmd
query user /server:サーバ名
```