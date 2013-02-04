a work in progress of a community created migration guide from v2 to v3

# Database Engine Changes 

## MySQL
### V2:
    F3::set('DB',
    new DB(
        'mysql:host=localhost;port=3306;dbname=mysqldb',
        'admin',
        'p455w0rD'
        )
    );

### V3: 
    $db=new DB\SQL(
        'mysql:host=localhost;port=3306;dbname=mysqldb',
        'admin',
        'p455w0rD'
     ); 


# ORM Changes
V2 used a concept named Axons. in V3, Axons have been dropped and renamed the Data Mapper Object.

## Data Mapper Object

### V2:
    $user=new Axon('users');
    $user->load('userID="tarzan"');

### V3:
    $user=new DB\SQL\Mapper($db,'users'); 
        // $db is your db engine connection object, 'users' is your table name
    $user->load(array('userID=?','tarzan'));
        // load a record where field 'userID' = 'tarzan'

