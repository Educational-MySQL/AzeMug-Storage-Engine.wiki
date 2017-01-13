Biz bu proyektdə, yerli `AzeMUG` adlı storage engine yazmağı nəzərdə tutmuşuq.
Təbii ki, bu 3-5 sətr kod olmayacaq və bu səbəbdən, bu tip iri proyektlərin prosesini mərhələlərlə izah etməyə çalışmaq yaxşıdır. 
Ümumiyyətlə isə, Test-Driven metodundan istifadə edəsi olsaq, best practice bu yöndədir ki, hər dəfə koda əlavələr etdikdə, yeni funksionallıq əlavə etdikdə, onu test etməli, uğurlu olduqda davam etməliyik.

Ümumiyyətlə isə, işlək bir Storage Engine bəzi core(əsas) funksionallıqları özündə birləşdirməlidir. 

1. [_Stubbing the engine_](https://github.com/Educational-MySQL/AzeMug-Storage-Engine/wiki/Stage-1:-Stubbing-the-Engine-%5C-AzeMUG-enginen%C4%B1n-install-olunmas%C4%B1) - İlkin mərhələ, storage engine-ı MySQL Server-ə uğurla plug-in etməkdir.Yəni, mən storage engine-ı plugin kimi install edə bilməliyəm. Daha sonra, boş bir cədvəl yarada bilməliyəm. Nümunə:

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

2. Cədvəllərlə iş (working with tables) - Ümumiyyətlə biz fiziki təbəqənin abstraktlaşdırılmasından danışırıqsa, bu zaman belə çıxır ki, storage engine-ımız fayllarla düzgün işləməlidir. Daha dəqiq desək fayl üzərində, yaratma(creating), açma(opening), bağlama(closing) və silmə(deleting) əməliyyatlarını düzgün yerinə yetirməlidir. Bu mərhələdə, bizim engine fayllarla işləmək üçün lazım olan əməliyyatları dəstəkləməlidir.

3. Məlumatın oxunması və yazılması (reading and writing data) - Storage Engine-a həqiqi engine demək üçün ən azından məlumatı cədvələ(fayla) yazıb və oxumaq lazımdır. Bu mərhələdə, bu iş üçün lazım olan kod əlavə olunmalıdır.

4. Məlumatın yenilənməsi və silinməsi (updating and deleting data) - Sizin storage engine application-lar üçün faydalı olması üçün, məlumatın yenilənməsi və silinməsini dəstəkləməlidir. 

5. Məlumatın indexlənməsi (indexing the data)  - Tam funksional storage engine, sürətli təsadüfi oxuma(random reads) və range sorğuları dəstəkləmək üçün indexləmə dəstəyi təqdim etməlidir. Sözsüz ki, bu bəlkə də, storage engine development prosesin ən mürəkkəb hissələrindən biridir. İndexləmə alqoritmlərindən sadəsini seçib istifadə etməyə çalışacıq.

6. Tranzaksiya dəstəyi - Çox güman ki, bizim storage engine həm də tranzaksiya dəstəyi təqdim edəcək. Bu mərhələdə, bizim storage engine həqiqi relasional storage mexanizm olacaq.