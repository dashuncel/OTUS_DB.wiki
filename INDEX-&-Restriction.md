# Индексы и ограничения

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-361a70b6-7fff-9651-3f3c-31bcf8ce338c"><div dir="ltr" style="margin-left:0pt;" align="left">

№ | Сущность | Поля и ограничения | Возможные запросы | Индексы
-- | -- | -- | -- | --
1 | person | * person_id PK* surname NOT NULL* name NOT NULL * patronymic * email* birthdate * okato * town * street * address * phone NOT NULL | Все запросы к данной таблице будут всегда джойниться со связанными с ней таблицами (студент, препод, родитель, менеджер).* Географическое распределение студентов* Возрастные группы студентов | Простые индексы:* town* birthdate

</div></b><!--EndFragment-->
</body>
</html>