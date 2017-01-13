Bur mərhələdə, bizim engine-ımız ilkin xüsusiyyətləri təqdim etməlidir.
İlkin olaraq, cədvəl yaradarkən, CREATE əmrində engine-ı göstərə bilməliyik və base-table meta file olan .frm yaradılmalıdır.

Bu məqsədlə, `/storage` source direktoriyasında, `azemug` qovluğunu yaratmalıyıq. Daha sonra, source kodla bərabər gələn, `ha_example.h` və `ha_example.cc` fayllarını yeni yaratdığımız qovluğa kopyalamaq lazımdır.

![storage_engine_example](https://mysqlaz.files.wordpress.com/2017/01/storage_example_engine.png)

![/storage/azemug](https://mysqlaz.files.wordpress.com/2017/01/storage_azemug_folder.png)

Daha sonra, `azemug/ha_example.cc` və `azemug/ha_example.h` fayllarının adlarını müvafiq olaraq, `azemug/ha_azemug.cc` və `azemug/ha_azemug.h` etmək lazımdır.

Həmçinin `azemug/ha_azemug.cc` və `azemug/ha_azemug.h` fayllarının içindəki, bütün "example" və "EXAMPLE" sözlərini "azemug" və "AZEMUG" olaraq dəyişdirmək lazımdır.

Daha sonra,`azemug/ha_azemug.cc`-nin ən sonunda `mysql_declare_plugin` hissəsi var. Plugin interface bu koddan istifade edib, storage engine-ı install edir.
Müvafiq dəyişiklər etsək, kodun son halı bu şəkildə olacaq:

```
mysql_declare_plugin(azemug)
{
  MYSQL_STORAGE_ENGINE_PLUGIN,
  &azemug_storage_engine,
  "AZEMUG",
  "Azerbaijan MySQL User Group",
  "Azemug storage engine",
  PLUGIN_LICENSE_GPL,
  azemug_init_func,                            /* Plugin Init */
  NULL,                                         /* Plugin Deinit */
  0x0001 /* 0.1 */,
  func_status,                                  /* status variables */
  azemug_system_variables,                     /* system variables */
  NULL,                                         /* config options */
  0,                                            /* flags */
}
mysql_declare_plugin_end;
```

Son olaraq biz MySQL-i source-dan configure etdikdə, bizim proyektimiz üçün müvafiq make faylın yaradıla bilməsi üçün, `CMakeLists.txt` faylını `/storage/azemug` qovluğunda yaratmalıyıq. Faylın içində aşağıdakılar yer alır:

```
SET(AZEMUG_PLUGIN_STATIC "azemug")
SET(AZEMUG_PLUGIN_DYNAMIC "azemug")
SET(AZEMUG_SOURCES ha_azemug.cc ha_azemug.h azemug_data.cc azemug_data.h)
MYSQL_ADD_PLUGIN(azemug ${AZEMUG_SOURCES} STORAGE_ENGINE MODULE_ONLY)
```

QEYD: `azemug_data.cc` və `azemug_data.h` faylları bizim proyektin repo-sunda yerləşir.

#AzeMUG storage Engine-ı test edirik:

Qəbul etsək ki, biz MySQL-i öz dəyişikliklərimizlə bərabər uğurla compile edib, start etmişik. O zaman biz, `plugin_dir` dəyişənin göstərdiyi yerə `ha_azemug.so` faylını kopyalayıb, serverimizi restart edirik.

Mənim üçün bu path aşağıdakı kimidir:

```
select @@plugin_dir\G
*************************** 1. row ***************************
@@plugin_dir: /home/sh/REPOS/MYSQL_DEV_ACTIONS/mysql_oracle/mysql-server/5.6.35/lib/plugin/
1 row in set (0.00 sec)
```
```
sh@sh-ubuntu:~/REPOS/MYSQL_DEV_ACTIONS/mysql_oracle/mysql-server/5.6.35/lib/plugin$ ls | grep ha
ha_azemug.so
```

Storage engine-ı aktivləşdiririk:

`install plugin azemug soname 'ha_azemug.so';`

Heç bir error yoxdursa, cədvəl yarada bilərik:
```
CREATE TABLE `t1` (
  `i` int(11) DEFAULT NULL
) ENGINE=AZEMUG DEFAULT CHARSET=utf8
```

Cədvəlin meta faylının yaranmasını yoxlayırıq:
```
sh@sh-ubuntu:~/sandboxes/msb_5_6_35/data/str$ ls
db.opt  t1.frm
```

Biz cədvəlimizin hal-hazırkı vəziyyəti ilə, hətta insert və select əmrlərini də yerinə yetirə bilərik. Lakin, nəzərə almalıyıq ki, bu mərhələdə bizim storage engine, data file(tablespace) yaratmır və bu fayllar işləyə bilmir.
Verilmiş insert görməzdən gəlinir:

```
mysql [localhost] {msandbox} (str) > insert into t1(i) values(1);
Query OK, 1 row affected (0.00 sec)

mysql [localhost] {msandbox} (str) > insert into t1(i) values(2);
Query OK, 1 row affected (0.00 sec)

mysql [localhost] {msandbox} (str) > select * from t1;
Empty set (0.00 sec)
```

Təbrik edirik. Siz MySQL üçün yeni Storage Engine yazmağın birinci mərhələsini bitirmiş oldunuz.