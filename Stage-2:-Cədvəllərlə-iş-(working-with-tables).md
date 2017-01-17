Hörmətli dostlar bu mərhələdə bizim storage engine-ımız data faylları yaratmağı(create), açmağı(open), bağlamağı(close), silməyi(delete) bacaracaq. Bu mərhələdə sadə(basic) file-handling işlərini əlavə edəcik.
MySQL fayllarla işləmək üçün, platform safe fayl İ/O kodlarını hazır şəkildə bizə təqdim edir. Bu funksiyalar low-level funksiyaları encapsulate edir. `/mysys` qovluğuna nəzər yetirdikdə bu tip işlər üçün bəzi kodları görə bilərsiniz.
* my_create(...) - Fayl yaratmaq
* my_open(...) - Faylı açmaq
* my_read(...) - Fayldan məlumat oxumaq
* my_write(...) - Fayla məlumat yazmaq
* my_delete(...) - Faylı silmək
