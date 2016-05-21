The class must inherits from Table class

##Add primary key field
Primary key can be auto increment

```cpp
NUT_PRIMARY_AUTO_INCREMENT(id)
NUT_DECLARE_FIELD(int, id, id, setId)
```

for declaring primary key use NUT_PRIMARY_KEY macro, if primary key is auto increment use NUT_PRIMARY_AUTO_INCREMENT

##Declare field
```cpp
NUT_DECLARE_FIELD(type, property_name, read_method_name, write_method_name)
```

## Sample table
```cpp
class Post : public Table
{
    Q_OBJECT

    NUT_PRIMARY_AUTO_INCREMENT(id)
    NUT_DECLARE_FIELD(int, id, id, setId)

    NUT_NOT_NULL(title)
    NUT_LEN(title, 50)
    NUT_DECLARE_FIELD(QString, title, title, setTitle)

    NUT_DECLARE_FIELD(QDateTime, saveDate, saveDate, setSaveDate)

    NUT_DECLARE_FIELD(QString, body, body, setBody)
public:
    explicit Post(QObject *tableSet = 0);

};
```