1.Interface

GET /users?timestamp={long}  @returns List<User>
GET /depts?timestamp={long}  @returns List<Dept>
GET /posts?timestamp={long}  @returns List<Post>
GET /occupies?timestamp={long}  @returns List<Occupy>

Parameters:
timestamp: unix timestamp(seconds from 1970/01/01), return entities' update timestamp should be >= timestamp
optional.

2. Data structure
User:
{ 
account: {string},
name: {string},
email: {string},
timestamp: {long},
disabled: {boolean}
}
Dept:
{ 
organizeId: {string},
organizeName: {string},
parentOrganizeId: {string},
independent: {string},
timestamp: {long},
disabled: {boolean}
}
Post:
{ 
postCode: {string},
postName: {string},
formal: {boolean},
timestamp: {long},
disabled: {boolean}
}
Occupy:
{ 
account: {string},
postCode: {string},
deptCode: {string},
userCode: {string},
timestamp: {long},
disabled: {boolean}
}