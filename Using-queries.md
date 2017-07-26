# Creating query
```cpp
auto q = db.posts().query();
```
You can also create query in one command:
```cpp
auto q = db.posts().query()
    ->setWhete(Post::idField() == 1)
    ->toList();
```
Now _q_ contains **QList<Post*>** and can be used in code. query has other commands like: sum, avg, max, min and etc

```cpp
auto post = db.posts().query()
    ->setWhete(Post::idField() == 1)
    ->first();

if(post)
    qDebug() << "Post found in database";
else 
    qDebug() << "No post found!";

```


```cpp
auto post = db.posts().query()
    ->setWhete(Post::idField().in(QList<int>() << 1 << 2 << 3 << 4) || Post::isAccepted())
    ->first();
```