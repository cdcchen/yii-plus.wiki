### 组件配置

```
'userConfig' => [
    'class' => 'yiiplus\config\UserConfig',
    'db' => 'db',
    'cachen' => 'cache',
]
```


首先获取userConfig组件实例：

```
$config = Yii::$app->get('userConfig');
```


添加配置选项

```
$result = $config->add($userId, $key, $value);
```


更新配置选项

```
$result = $config->set($userId, $key, $value);
```

> 更新配置选项方法会自动判断原来是否已经存在选项，如果有，执行set，没有执行add。


获取某个用户的某个配置选项

```
$config = Yii::$app->get('userConfig');
$value = $config->get($userId, $key);
```


删除配置选项

```
$config = Yii::$app->get('userConfig');
$result = $config->delete($userId, $key);
```