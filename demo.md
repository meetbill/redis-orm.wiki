## demo
> 操作
```
class User(redisorm.Model):
    pass

User.objects.create(name='wangbin', age=26)
```
> 内部变动
```
SADD redisorm:user:__all__ 39NzUg3sOmD7ZDe1
SET redisorm:user:object:39NzUg3sOmD7ZDe1  (dp0S'age'p1I26sS'name'p2S'wangbin'p3s.
SADD redisorm:user:object:39NzUg3sOmD7ZDe1:tags age:26 name:wangbin
SADD redisorm:user:tags:age:26 39NzUg3sOmD7ZDe1
SADD redisorm:user:tags:name:wangbin 39NzUg3sOmD7ZDe1
```