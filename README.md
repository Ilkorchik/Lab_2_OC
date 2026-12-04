# Лабораторная работа № 2. Работа с терминалом и оболочкой Bash

**Выполнил:** [Корольчук Илья Олегович]  
**Группа:** [ИИ 23]  
**Операционная система:** Astra Linux Special Edition 1.7.3  
---
## Цель работы
Изучить различия между системной/виртуальной консолью, терминалом и командной оболочкой; освоить базовые навыки работы в оболочке Bash:
навигацию по файловой системе, работу с переменными окружения, историей команд, перенаправлением стандартных потоков ввода-вывода, конвейерами и управлением процессами.
---
## Выполнение работы
### Задание 1
1. Определите файл tty текущей сессии псевдотерминала.
   <img width="796" height="248" alt="1" src="https://github.com/user-attachments/assets/1924f09e-761d-4cb2-84dd-d45660245ca6" />

2. Отправьте эхо на файл псевдотерминала. Для этого откройте новый терминал, отправьте приветствие.
   <img width="786" height="431" alt="2" src="https://github.com/user-attachments/assets/98ef4138-4b98-4491-9b75-9493023db681" />

3. Выведите на экран переменные $COLUMNS и $LINES.
   <img width="737" height="57" alt="3" src="https://github.com/user-attachments/assets/78580be5-feb0-4d32-b52d-d8bff20a8f32" />

4. Запустите sleep 9000 и через некоторое время нажмите Ctrl + C для прерывания команды.
   <img width="327" height="46" alt="24" src="https://github.com/user-attachments/assets/cc9577f8-810b-4ced-bad7-50f832e5ebea" />

5. Откройте утилиту mc, посмотрите иерархию файлов в mc и попробуйте закрытьее нажатием Ctrl + C.
   <img width="779" height="520" alt="4" src="https://github.com/user-attachments/assets/478ed35e-6800-44f8-9faa-766d29314e0e" />

6. Почему mc не закрывается через Ctrl + C?
   Ответ: mc перехватывает управляющие последовательности и комбинации клавиш, например, для работы с встроенной командной строкой.

### Задание 2
1. Прежде чем начать работать, узнайте, в какой рабочей директории вы находитесь.
   <img width="272" height="50" alt="5" src="https://github.com/user-attachments/assets/ad0188b4-7a96-498d-adc9-5995622ca023" />

2. Измените текущую директорию на etc.
   <img width="330" height="67" alt="6" src="https://github.com/user-attachments/assets/078137e3-7c48-4ae0-8360-60789e7fe87e" />
Что изменилось в строке ввода команд?
Символ домашнего каталога изменился на текущий путь

3. Проверьте еще раз рабочий каталог.
   <img width="304" height="50" alt="25" src="https://github.com/user-attachments/assets/477d2abc-e9fa-4fac-a7f6-9400b07803a8" />

4. Выведите список всех объектов командой ls.
   <img width="622" height="310" alt="7" src="https://github.com/user-attachments/assets/edd57635-ddc9-41cb-be6e-425abf32d2f9" />

5 и 6. Посмотрите на имя хоста, выведите командой cat на экран hostname. 
Сделайте копию hostname перед изменением перенаправления STDOUT. cat hostname > ~/hostname.old
   <img width="618" height="69" alt="8" src="https://github.com/user-attachments/assets/18826af5-5aab-4aa8-b145-d34f3ac26e49" />
Ответьте на вопрос: изменился ли файл после выполнения cat?
 Нет, cat только читает данные
Куда команда cat вывела содержимое файла?
 В поток вывода, подключённый к этому терминалу
Безопасна ли команда cat?
 Да, т.к. она только читает
Куда сохранился файл hostname.old?
 В домашний каталог

7. Проверьте, как сохранился бекап: cat < ~/hostname.old
   <img width="474" height="48" alt="9" src="https://github.com/user-attachments/assets/657145fd-8e17-408f-a29f-7c7757f6bb2b" />

8. Поменяйте имя хоста с помощью редактора nano:nano /etc/hostname
   <img width="797" height="511" alt="10" src="https://github.com/user-attachments/assets/4abe80c1-ae2a-4437-8227-f97602fac6f8" />
Ответьте на вопрос: почему подчеркивает красным цветом [ File „/etc/hostname“is unwritable ]?
 У пользователя отсутствуют права на запись в этот файл, для этого нужны права суперпользователя root

9. Повторите команду с повышенными правами. $ sudo !!
    <img width="788" height="226" alt="11" src="https://github.com/user-attachments/assets/af7320c2-1d13-45bf-a8f1-f293f3e4a873" />

1. Измените текст на dc-1 (будущее название хоста).
   <img width="785" height="605" alt="13" src="https://github.com/user-attachments/assets/6480237f-c12b-45b4-b43f-8c051c2cf4df" />

4. Сохраните нужный нам текст dc-1, нажимая Ctrl + O и Enter
   <img width="796" height="603" alt="14" src="https://github.com/user-attachments/assets/bbd5e3d3-95db-4c9f-9e78-b9396bd98742" />

6. Чтобы сменилось название хоста, выполните перезагрузку.
   <img width="799" height="689" alt="15" src="https://github.com/user-attachments/assets/18d6afd9-5bcd-4e8a-a756-6e0c4f951323" />

### Задание 3
1. Выведите приветствие текущему пользователю.
   <img width="581" height="50" alt="16" src="https://github.com/user-attachments/assets/d8a2ad16-1ee9-4e88-84bf-36fbe4d156f5" />
Где можно использовать приветствие и переменную $USER?
 В выводе персонализированного приветствия при входе в систему или открытии терминала.

2. Посмотрите, какие есть общие глобальные переменные окружения.
   <img width="773" height="355" alt="17" src="https://github.com/user-attachments/assets/c744051c-bc64-49f8-acf6-506ee47e20ca" />

4. Найдите с помощью grep фильтра в текстовых данных конвейером только LINES или COLUMNS.
   <img width="524" height="73" alt="18" src="https://github.com/user-attachments/assets/509adfcc-2db7-492a-a591-c472773d1d8f" />

5. Попробуйте перезапустить пк в текущем пользователе без root.
   <img width="357" height="46" alt="19" src="https://github.com/user-attachments/assets/eefce3ae-3560-407d-a8c2-1fb93a5ad1c8" />
Почему не получилось, посмотрев на переменную окружения $PATH:
 В переменной окружения $PATH обычного пользователя записаны только пользовательские каталоги,
 а системный каталог /sbin (где находится утилита reboot) в ней отсутствует

Какие бинарные файлы может запускать обычный пользователь.
  /usr/local/bin — локально установленные программы
  /usr/bin — основные пользовательские утилиты и приложения
  /bin — базовые системные утилиты (ls, cat, echo, pwd, bash)
  /usr/local/games и /usr/games — игровые пакеты

Какие файлы может запускать root пользователь.
/usr/local/sbin — локальные утилиты системного администратора;
/usr/sbin — системные утилиты администрирования (управление сетью, пользователями, службами);
/sbin — системные утилиты для загрузки, восстановления и перезагрузки системы (reboot, shutdown, fdisk, ifconfig)

Почему пользователь не может найти команду reboot, хотя она есть у root пользователя?
 Обычный пользователь не может запустить reboot, потому что эта утилита лежит в каталоге /sbin,
 которого нет в переменной $PATH обычного пользователя, он прописан только в $PATH суперпользователя root
 
<img width="653" height="88" alt="23" src="https://github.com/user-attachments/assets/9fc55642-192d-4827-99ca-a1524b5cc0e9" />


