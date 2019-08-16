## Artisan常用命令集

命令 | 功能 |备注
-----|-----|-----
php artisan make:controller [AbcController]| 快速创建一个控制器 |  `--resource` 带restful api方法
php artisan config:cache | 将所有配置参数进行缓存为一个文件 | 生产环境时一般要使用
php artisan config:clear | 清除配置缓存 | 
php artisan down| 要启用维护模式 |
php artisan down| 要启用维护模式，带上一句话 | --message="Upgrading Database" --retry=60
php artisan down| 要启用维护模式，允许指定的ip进入 | --allow=127.0.0.1 --allow=192.168.0.0/16
php artisan up| 要关闭维护模式 |
