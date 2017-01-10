Biz bu proyektdə, yerli `AzeMUG` adlı storage engine yazmağı nəzərdə tutmuşuq.
Təbii ki, bu 3-5 sətr kod olmayacaq və bu səbəbdən, bu tip iri proyektlərin prosesini mərhələlərlə izah etməyə çalışmaq yaxşıdır. 
Ümumiyyətlə isə, Test-Driven metodundan istifadə edəsi olsaq, best practice bu yöndədir ki, hər dəfə koda əlavələr etdikdə, yeni funksionallıq əlavə etdikdə, onu test etməli, uğurlu olduqda davam etməliyik.

Ümumiyyətlə isə, işlək bir Storage Engine bəzi core(əsas) funksionallıqları özündə birləşdirməlidir. 

1. _Stubbing the engine_ - İlkin mərhələ, storage engine-ı MySQL Server-ə uğurla plug-in etməkdir.Yəni, mən storage engine-ı plugin kimi install edə bilməliyəm. Daha sonra, boş bir cədvəl yarada bilməliyəm. Nümunə:

```
show plugins\G
*************************** 43. row ***************************
   Name: AZEMUG
 Status: ACTIVE
   Type: STORAGE ENGINE
Library: ha_azemug.so
License: GPL

mysql [localhost] {msandbox} (str) > create table t1(i int) engine=azemug;
Query OK, 0 rows affected (0.01 sec)

mysql [localhost] {msandbox} (str) > show create table t1\G
*************************** 1. row ***************************
       Table: t1
Create Table: CREATE TABLE `t1` (
  `i` int(11) DEFAULT NULL
) ENGINE=AZEMUG DEFAULT CHARSET=utf8
1 row in set (0.00 sec)
```
