# Функция save()

> Сохраняет изображение

Синтаксис: `$im->save($src, $mime_type, $quality);`

`$src` - адрес локального сохранения

`$mime_type` - mime-тип (`image/jpeg`, `image/png`, `image/gif`)

`$quality` - качество изображения: от 0 до 100 для jpeg, от 0 до 9 для png, для gif этот параметр не предусмотрен.