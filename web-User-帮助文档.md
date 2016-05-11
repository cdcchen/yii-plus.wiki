`User` 继承自 `yii\web\User`，并且新加了用户自定义配置选项的操作方法。

### 首先配置`userConfig`组件

```php
'userConfig' => [
    'class' => 'yiiplus\config\UserConfig',
    'db' => 'db',
    'cachen' => 'cache',
]
```

### 然后配置`user`组件

```php
'user' => [
    ...
    'userConfig' => 'userConfig',
    ...
]
```


首先获取`user`组件实例：

```php
$user = Yii::$app->get('user');
```

添加配置选项

```php
$result = $user->add($key, $value);
```


更新配置选项

```php
$result = $user->set($key, $value);
```

> 更新配置选项方法会自动判断原来是否已经存在选项，如果有，执行set，没有执行add。


获取某个用户的某个配置选项

```php
$value = $user->get($key);
```


删除配置选项

```php
$result = $user->delete($key);
```