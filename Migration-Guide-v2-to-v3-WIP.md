a work in progress of a community created migration guide from v2 to v3

# Database Engine Changes 

## MySQL
### V2:
```php
F3::set('DB',
    new DB(
        'mysql:host=localhost;port=3306;dbname=mysqldb',
        'admin',
        'p455w0rD'
    )
);
```

### V3:
```php
$db=new DB\SQL(
    'mysql:host=localhost;port=3306;dbname=mysqldb',
    'admin',
    'p455w0rD'
); 
```

**NEEDS PEER REVIEW:**
typically you would create the $db object once in your app's controller, and then it becomes a protected  php var. Then in your app's class method called by your route, you access the $db var through the app class extended from the controller class. See the app folder in the CMS demo example code download https://github.com/bcosca/fatfree/blob/archive/f3-3.0.1.cms.demo.zip

# ORM Changes
V2 used a concept named Axons. in V3, Axons have been dropped and renamed the Data Mapper Object.

## Data Mapper Object

### V2:
```php
$user=new Axon('users');
$user->load('userID="tarzan"');
//parameterized query:
$user->load(array('userID=:user',array(':user'=>'tarzan')));
```

### V3:
```php
$user=new DB\SQL\Mapper($db,'users'); 
    // $db is your db engine connection object, 'users' is your table name
$user->load('userID="tarzan"');
//parameterized query (named placeholders):
$user->load(array('userID=:user',array(':user'=>'tarzan')));
//parameterized query (positional placeholders):
$user->load(array('userID=? AND password=?','tarzan','ch1mp'));
```