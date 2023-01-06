# Индексы и ограничения

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-caab529f-7fff-6840-77f8-65b2e85a04eb"><div dir="ltr" style="margin-left:0pt;" align="left">

№ | Сущность | Назначение | Поля и ограничения | Возможные запросы | Индексы
-- | -- | -- | -- | -- | --
1 | person | Человек | person_id PKsurname NOT NULLname NOT NULLpatronymicemailbirthdateokato townstreetaddressphone NOT NULL | Все запросы к данной таблице будут всегда джойниться со связанными с ней таблицами (студент, препод, родитель, менеджер). | Простые индексы:town

</div></b><!--EndFragment-->
</body>
</html>