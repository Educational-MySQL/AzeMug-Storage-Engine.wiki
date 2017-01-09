İlk öncə bunu qeyd etməliyik ki, MySQL-in pluggable arxitekturası, bir neçə müxtəlif storage engine-lardan istifadə etməyimizə imkan yaradır. Əslində, bu bəlkə də MySQL-in ən güclü tərəflərindəndir.

Bundan əlavə gəlin, bizə maraqlı olan iki yeni anlayışı təqdim edək. Logical layer və Physical layer.
Məntiqi təbəqə bizim üçün qısa olaraq, cədvəl və onun data-sıdır. Yəni mən sorğu göndərirəm və nəticəsini alıram. Mən select yazıram, geriyə mənə lazım olan məlumatlar gəlir. Bu təbəqəyə biz, query processing, transaction management və.s aid edə bilərik.

Lakin, maraqlısı budur ki, mən cədvəl yaratdıqda, o cədvələ məlumat daxil etdikdə, məlumat oxuduqda, istənilən halda fiziki bir fayla müraciət edirik. Yəni, mən cədvəl yaratdıqda, həmin cədvəl aid olduğu database-in qovluğunda fiziki bir fayl kimi görsənir. Data file dediyimiz bu ümumi anlayış(İnnoDB cədvəllər üçün bu .ibd fayldır), həmin fiziki faylın abstrakt adıdır. Data Dictionary-də isə metadata məlumatlar saxlanılır, lakin bu özü də system tablespace-də yer alır. System tablespace də yenə hər hansı fayldır. 
Dolayısı ilə, bizdən tamamilə mücərrədləşdirilmiş bu Storage\Physical təbəqəni öz ehtiyaclarımıza uyğun dəyişib, yenisini yaza bilərik. 
Misal üçün, Facebook öz ehtiyaclarına uyğun Storage Engine yazıb - [MyRocks](https://github.com/facebook/mysql-5.6/wiki/Getting-Started-with-MyRocks)

Yaxşı Storage Engine nədir?
Storage-engine plugin ümumi MySQL arxitekturasında yer alan, xüsusi software təbəqəsidir.
Storage-engine Server üçün aşağı təbəqə(low-level) I/O əməliyyatlarını təmin etməli, physical layer-i(fiziki təbəqəni) logical layer-dən(məntiqi təbəqədən) abstraktlaşdırmalıdır.
Qısa olaraq, mən, `create table` əmrini verdikdə, müvafiq storage engine bizim xəbərimiz olmadan, data file-ı yaradır. Eyni qaydada, mən, `drop table` əmrini icra etdikdə, tamamilə şəffaf qaydada cədvəlin bütün fayllarını silməlidir və.s