# How to join classes 

## In master class

```cpp
    NUT_DECLARE_CHILD_TABLE(Score, scores)
```

In this case scores if of type _TableSet<Score>_. so it should be initialized in constructor.

```cpp
Post::Post(QObject *parent) : Table(parent),
    m_id(0), m_title(""),
    m_scores(new TableSet<Score>(this))
{

}

NUT_IMPLEMENT_CHILD_TABLE(Post, Score, scores)
```

The macro _NUT_IMPLEMENT_CHILD_TABLE_ will be put codes of child class implement

## In slave class

In header:
```cpp
    //                      Class type   key type     name     read method      write method
    NUT_FOREIGN_KEY_DECLARE(Post,        int,         post,    post,            setPost)
```


In source:
```cpp
    NUT_FOREIGN_KEY_IMPLEMENT(Score, Post, int, post, post, setPost)
```

## More example
Master class sample:
 * [post.cpp](https://github.com/HamedMasafi/Nut/blob/master/test/common/post.cpp)
 * [post.h](https://github.com/HamedMasafi/Nut/blob/master/test/common/post.h)

Slave class sample:
 * [score.cpp](https://github.com/HamedMasafi/Nut/blob/master/test/common/score.cpp)
 * [score.cpp](https://github.com/HamedMasafi/Nut/blob/master/test/common/score.h)