# UserFilter
* 用于通过岗位、部门来表示一组用户的范围 

# Syntax
```
(DEPT2|*|#)[=|*|#]:(POST1|*|#),(DEPT2|*|#)[=|*|#]:(POST1|*|#),... 
```

# 举例：
* 范例部门树：
  * `University`(某某大学) 
    * `Computer`(计算机学院，独立部门) 
      * `HW`(硬件系)
      * `SW`(软件系)
    * `History`(历史学院，独立部门)
    * `Office`(校办公室)

* 范例岗位列表：
  * `Student`(学生，身份岗) 
  * `Teacher`(教师，身份岗) 
  * `Director`(部门负责人，非身份岗)

| UserFilter | Explained | 
|------------|-----------|
| Computer | `计算机系`及其所有下属(`软件系`, `硬件系`)的`学生`和`教师` | 
| Computer:# | 同上 | 
| Computer*:# | 同上 | 
| Computer:* | `计算机系`及其所有下属(`软件系`, `硬件系`)的所有人员(`学生`、`教师`和`部门负责人`) |
| Computer=:Student | 直接属于`计算机系`的`学生`，不包含其下属部门下的学生 |
| University+:Director | `某某学校`和`校办公室`的`部门负责人`，不包含`计算机系`的任何用户 | 
| :Teacher | 所有`教师` | 
| *:Teacher | 同上 | 
| SW:Teacher,Computer:Teacher | `计算机系`及其所有下属部门的所有`教师` | 

