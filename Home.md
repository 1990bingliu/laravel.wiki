Welcome to the Vagrant wiki!


# 使用Homestead的坑
从git 下载好Homestead后`git clone https://github.com/laravel/homestead.git ~/Homestead`

版本已切换为最新的稳定版本 `git checkout v9.0.7`

进入Homestead文件夹后，执行`vagrant up`后报错
```
D:\laravel\Homestead>vagrant up
Check your Homestead.yaml (or Homestead.json) file, the path to your private key does not exist.
```
说明Homestead.yaml中指定的秘钥路径中没有秘钥，电脑没生成ssh秘钥，要生成秘钥。

```
# Homestead.yaml 
authorize: ~/.ssh/id_rsa.pub
```

* 解决办法 git-bash中执行ssh-keygen
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

再执行`$ vagrant up` 可正常启动