## 使用手册

```
>>> import redisorm
>>> class User(redisorm.Model):pass
... 
>>> User.objects.create(name='wangbin', age=26)
<User id:7sUIUWwyR6sWwZ2c attrs:{'age': 26, 'name': 'wangbin'}>
>>> User.objects.create(name='meetbill', age=26)
<User id:OtQvBupGWpOA2mwN attrs:{'age': 26, 'name': 'meetbill'}>
>>> User.objects.find(age=26)
<redisorm.managers.ModelResultSet object at 0x15de690>
>>> User.objects.find(age=26).list()
[<User id:7sUIUWwyR6sWwZ2c attrs:{'age': 26, 'name': 'wangbin'}>, <User id:OtQvBupGWpOA2mwN attrs:{'age': 26, 'name': 'meetbill'}>]
>>> User.objects.find(age=26).list()[0].tags
[u'name:wangbin', u'age:26']
```