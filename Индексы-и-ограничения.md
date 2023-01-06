# Индексы и ограничения

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-253a0f7f-7fff-b05e-9283-f000a51e42a9"><div dir="ltr" style="margin-left:0pt;" align="left">

№ | Сущность | Назначение | Поля и ограничения | Возможные запросы | Индексы
-- | -- | -- | -- | -- | --
1 | person | Человек | *person_id PK*surname NOT NULL*name NOT NULL * patronymic * email 
* birthdate*okato *town*street*address*phone NOT NULL | Все запросы к данной таблице будут всегда джойниться со связанными с ней таблицами (студент, препод, родитель, менеджер). | Простые индексы:town

</div></b><!--EndFragment-->
</body>
</html>