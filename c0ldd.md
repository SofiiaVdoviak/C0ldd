# Звіт з проходження машини ColddBox (VulnHub CTF)

У цьому документі наведено розгорнуте пояснення до завдання Capture the Flag (CTF), опублікованого на сайті VulnHub автором "C0ldd". Відповідно до наданої автором інформації, рівень складності цього CTF — **ЛЕГКИЙ**, а мета — отримати root-доступ до цільової машини та знайти файли-флаги.

**Для проходження цього CTF необхідно володіти:**

- Базовим знанням команд Linux
    
- Розумінням мережевих сервісів
    
- Навичками використання інструментів для тестування на проникнення
    
- Базовим розумінням мов програмування (Python, PHP)

## 1. Отримання IP-адреси цільової машини

Спочатку перевіряємо нашу власну IP-адресу в мережі за допомогою команди `ip a`.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/540b9f6d-84e5-48d1-b496-19346ca6bbb9" />

**Рис. 1.** Вивід команди `ip a`, де видно мережеві інтерфейси атакуючої машини Калі.

Далі знаходимо ціль у мережі:

Bash

```
sudo netdiscover -r 10.0.2.0/24
```

> **Відповідь на питання:** Яка з команд буде працювати швидше? `sudo netdiscover` або `sudo netdiscover -r 10.0.2.0/24`? **Швидше спрацює команда `sudo netdiscover -r 10.0.2.0/24`.** Використання параметра `-r` змушує інструмент сканувати лише вказаний діапазон (у даному випадку підмережу `/24`). Якщо запустити `netdiscover` без аргументів, він почне автоматично перебирати та сканувати безліч стандартних локальних діапазонів (192.168.x.x, 10.x.x.x, 172.16.x.x тощо), що займе значно більше часу.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/38e7334d-ea92-415b-9cc7-ee4b82613e75" />

**Рис. 2.** Робота команди `netdiscover` та інструменту `hydra` (підготовка), де виявлено цільову IP-адресу `10.0.2.5`.

## 2. Сканування відкритих портів цільової машини

> **Відповідь на питання:** В чому різниця між командами `sudo nmap -A --reason 10.0.2.12` та `sudo nmap -sV --reason 10.0.2.12`?
> 
> - `-sV` — це базове сканування, яке просто визначає, які сервіси запущені на відкритих портах та їхні версії. Воно працює швидше.
>     
> - `-A` (Aggressive scan) — це комплексне сканування, яке включає в себе визначення версій сервісів (`-sV`), визначення операційної системи (`-O`), сканування за допомогою базових Nmap скриптів (`-sC`) та трасування маршруту (`--traceroute`). Ця команда дає набагато більше інформації, але працює значно довше.
>     

У нашому випадку ми проводимо детальне сканування:

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/379e8b4d-6b5f-40c1-bbe6-6b66bae3e901" />

**Рис. 3.** Головна сторінка вебсервера The ColddBox, доступна за IP-адресою цілі.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/937d7a64-c76e-41ad-aab2-43eeafb78bbc" />

**Рис. 4.** Початок сканування за допомогою `nmap -sC -sV -v $IP`, де виявлено відкритий порт 80 (HTTP).

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/b1102e44-c5a9-4e56-be7d-eb8c2303e07c" />

**Рис. 5.** Детальний вивід Nmap, що показує роботу Apache httpd 2.4.18 та WordPress 4.1.31 на 80 порту.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/2f5ce9d6-a245-4b22-9a6f-ec98a7229b03" />

**Рис. 6.** Продовження виводу Nmap, де виявлено відкритий нестандартний порт 4512, на якому працює служба SSH (OpenSSH 7.2p2).

## 3. Дослідження вебсервера та перебір паролів

Ми бачимо, що на цілі працює WordPress. Відкриваємо сторінку логіну (`/wp-login.php`) та намагаємось знайти валідних користувачів за допомогою виклику помилок.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/8e555cdc-2b48-446e-8e80-149ebd865d00" />

**Рис. 7.** Стандартна форма входу WordPress на цільовій машині.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/a3b478ee-d5a7-4bbc-91d0-6ca47a167b7e" />

**Рис. 8.** Введення випадкового імені користувача повертає помилку: "Invalid username".

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/c2d55cbf-c119-4b91-9bcf-dd2c80fc32e9" />

**Рис. 9.** Введення імені `c0ldd` повертає іншу помилку: "The password you entered for the username c0ldd is incorrect", що підтверджує існування цього користувача.

Одночасно скануємо директорії за допомогою `gobuster`:

Bash

```
gobuster dir -u http://10.0.2.5/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.tx
```

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/402285a2-f104-4d13-ad57-c8d778fbde01" />

**Рис. 10.** Результат роботи Gobuster: виявлено приховану директорію `/hidden` та стандартні директорії WP.

Переходимо за знайденим посиланням `/hidden`:

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/f1e2c1e7-6550-4124-ae24-2e17b47159d7" />

**Рис. 11.** Вміст сторінки `/hidden/`: повідомлення від Philip до C0ldd із проханням передати пароль для Hugo.

Далі застосовуємо `wpscan` для переліку користувачів та брутфорсу:

Bash

```
wpscan --url http://10.0.2.5/ -e
```

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/4e7a318a-2e63-4f57-a3f5-a4854ad11ab5" />

**Рис. 12.** WPScan ідентифікує трьох користувачів: philip, c0ldd, hugo.

> **Відповідь на питання:** Чому ми обираємо саме користувача "c0ldd" для проведення брутфорсу? Повідомлення у директорії `/hidden` чітко вказує на те, що користувач "C0ldd" має права змінювати паролі інших користувачів (наприклад, Hugo). Це свідчить про те, що `c0ldd` є адміністратором цього WordPress-сайту. Доступ до акаунту адміністратора дасть нам змогу редагувати теми та завантажити реверс-шел.

Проводимо брутфорс за словником RockYou:

Bash

```
wpscan --url http://10.0.2.5/ -U c0ldd -P /usr/share/wordlists/rockyou.txt
```

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/3c15c3e1-cc49-4cd3-92c9-efb721a4408b" />

**Рис. 13.** Успішний результат брутфорсу у WPScan: знайдено пароль для `c0ldd` — `9876543210`.

## 4. Отримання Initial Access (Реверс-шел)

Маючи креденшіали, ми входимо в панель адміністратора WordPress. Шукаємо можливості впровадження коду для створення реверс-шелу. Для цього переходимо в `Appearance -> Editor`.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/981229e7-8bfa-4950-99cd-cafd4d847ad3" />

**Рис. 14.** Панель керування темами (Editor) у WordPress, де можна редагувати файли активної теми (Twenty Fifteen).

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/796f9022-8a9e-4db3-b913-4ad9dec5bf5d" />

**Рис. 15.** Копіювання PHP-скрипта реверс-шелу з відомого репозиторію pentestmonkey на GitHub.

Замінюємо код у файлі `footer.php` на код з `php-reverse-shell.php`, попередньо змінивши IP на нашу атакуючу машину та вказавши порт (наприклад, 3421).

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/93b041e2-07f8-4bfc-a1ed-892c82a43db5" />

**Рис. 16.** Вибір шаблону `footer.php` для модифікації коду.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/b1a3a24a-4335-4d14-8790-a408b33c5a1a" />

**Рис. 17.** Вставлений код реверс-шелу з вказаним IP та портом (3421) атакуючої машини.

На Калі запускаємо слухача:

Bash

```
nc -lvnp 3421
```

Після оновлення головної сторінки сайту (яка завантажує футер), отримуємо з'єднання.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/da9b592a-77be-477a-baba-5e6a618b19a0" />

**Рис. 18.** Успішне підключення у терміналі (користувач `www-data`), після чого ми "оживляємо" шел командою `python3 -c 'import pty; pty.spawn("/bin/bash")'`.

## 5. Підвищення привілеїв (Privilege Escalation)

Отримавши доступ до оболонки, переходимо до дослідження конфігураційних файлів сайту.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/33ad3420-2ceb-4d7c-9779-3baab84f72c3" />

**Рис. 19.** Навігація директоріями сервера, зокрема `/var/www/html`, та відображення списку файлів, де є `wp-config.php`.

Переглядаємо вміст файлу конфігурації:
<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/2635ff5d-e1c7-4c80-a188-4faaa162ed62" />

**Рис. 20.** Читання файлу `wp-config.php` за допомогою `cat`. У коді виявлено пароль бази даних: `cybersecurity`.

Спробуємо використати цей пароль для зміни користувача на `c0ldd`, оскільки люди часто використовують однакові паролі:

Bash

```
su c0ldd
```

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/48111146-760c-41ee-a496-4fcfb8fa3d00" />

**Рис. 21.** Успішна зміна користувача на `c0ldd` (команда `su c0ldd`) з використанням знайденого пароля `cybersecurity`.

Переходимо до домашньої директорії користувача та зчитуємо перший прапорець:

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/a5ca1a4f-4693-489d-9aa7-e61d2d33c74a" />

**Рис. 22.** Перехід до `/home/c0ldd` та зчитування файлу `user.txt`, який містить рядок у кодуванні Base64.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/148c6d97-34ff-447b-acd4-4b26642c60c7" />

**Рис. 23.** Декодування знайденого рядка через онлайн-сервіс base64decode.org, що дає результат: "Felicidades, primer nivel conseguido!".

Перевіряємо, які права має користувач `c0ldd` у системі за допомогою `sudo -l`.
<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/fe4b6043-6a41-4308-8e9f-63cd005c7872" />

**Рис. 24.** Виконання команди `sudo -l` показує, що користувач `c0ldd` має право запускати `/usr/bin/vim`, `/usr/bin/chmod` та `/usr/bin/ftp` від імені root без введення додаткового пароля.

Використовуючи будь-який з цих бінарників (наприклад, через FTP з командою `!/bin/bash` або через Vim з командою `:!/bin/bash`), ми отримуємо права суперкористувача.

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/e45f5999-7e3e-41d2-bd8d-285e005b95fa" />
**Рис. 25.** Фінальний скріншот, що демонструє успішне отримання root-прав (відображається запрошення `root@ColddBox-Easy:~#`). Система повністю скомпрометована.


