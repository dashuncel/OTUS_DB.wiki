# Индексы и ограничения

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-20950939-7fff-cf6e-ab5b-03e6d195b04c"><div dir="ltr" style="margin-left:0pt;" align="left">

№ | Сущность | Поля и ограничения | Возможные запросы | Индексы
-- | -- | -- | -- | --
1 | person | * person_id PK <br/>* surname NOT NULL <br/> * name NOT NULL * patronymic* email* birthdate* okato * town* street* address* phone NOT NULL | Все запросы к данной таблице будут всегда джойниться со связанными с ней таблицами (студент, препод, родитель, менеджер).* Географическое распределение студентов* Возрастные группы студентов | Простые индексы:* town* birthdate

</div></b><!--EndFragment-->
</body>
</html>