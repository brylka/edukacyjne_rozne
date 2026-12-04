# Debian – serwer FTP: vsftpd, ProFTPD, Pure-FTPd i SFTP (tryb tekstowy)

**Dla kogo:** uczniowie technikum (kwalifikacja INF.02)
**Założenie:** Debian (najnowsza wersja) w VirtualBox, bez środowiska graficznego. Znasz już podstawy z materiału *„Debian – pierwsze kroki w trybie tekstowym”* (sudo, nano, użytkownicy, grupy, uprawnienia, systemctl, sieć). Przyda się też materiał *„Debian – serwer WWW”* (certyfikaty, `ss`, diagnostyka).
**Cel:** postawić serwer FTP, skonfigurować użytkowników lokalnych, zamykanie w katalogu (chroot), dostęp anonimowy, listy dozwolonych użytkowników, tryb pasywny i szyfrowanie (FTPS) – najpierw w **vsftpd** (najczęściej na egzaminie), potem **to samo w ProFTPD**, krótko w **Pure-FTPd**, a na koniec **SFTP** (bezpieczny następca FTP przez SSH).

> 💡 **Jak korzystać z materiału:**
> - **Ścieżka A – vsftpd** – podstawowa, przerób ją w całości.
> - **Ścieżka B – ProFTPD** – robi **te same rzeczy** innym serwerem. Konfiguracja wygląda jak w **Apache** (bloki `<Directory>`, `<Limit>`).
> - **Ścieżka C – Pure-FTPd** – krótko: inny styl konfiguracji (jedna opcja = jeden plik) i **użytkownicy wirtualni**.
> - Serwery FTP **zastępują się nawzajem** (wszystkie chcą port 21). Przed instalacją kolejnego wyłącz poprzedni (Część 13) albo użyj osobnej maszyny wirtualnej.
> - Części 1–2 i 21–22 są wspólne dla wszystkich serwerów.

---

## Spis treści

**Wspólne**
1. [CZĘŚĆ 1: Jak działa FTP](#część-1-jak-działa-ftp)
2. [CZĘŚĆ 2: Przygotowanie – sieć, klienci, użytkownicy testowi](#część-2-przygotowanie--sieć-klienci-użytkownicy-testowi)

**Ścieżka A – vsftpd**

3. [CZĘŚĆ 3: Instalacja vsftpd](#część-3-instalacja-vsftpd)
4. [CZĘŚĆ 4: Plik konfiguracyjny vsftpd.conf](#część-4-plik-konfiguracyjny-vsftpdconf)
5. [CZĘŚĆ 5: Użytkownicy lokalni i zapis plików](#część-5-użytkownicy-lokalni-i-zapis-plików)
6. [CZĘŚĆ 6: Chroot – zamknięcie użytkownika w katalogu](#część-6-chroot--zamknięcie-użytkownika-w-katalogu)
7. [CZĘŚĆ 7: Dostęp anonimowy](#część-7-dostęp-anonimowy)
8. [CZĘŚĆ 8: Kto może się logować – listy użytkowników](#część-8-kto-może-się-logować--listy-użytkowników)
9. [CZĘŚĆ 9: Własne katalogi, katalog wspólny, limity, baner](#część-9-własne-katalogi-katalog-wspólny-limity-baner)
10. [CZĘŚĆ 10: Tryb pasywny i zapora](#część-10-tryb-pasywny-i-zapora)
11. [CZĘŚĆ 11: FTPS – szyfrowanie w vsftpd](#część-11-ftps--szyfrowanie-w-vsftpd)
12. [CZĘŚĆ 12: Logi i diagnostyka vsftpd](#część-12-logi-i-diagnostyka-vsftpd)

**Ścieżka B – ProFTPD**

13. [CZĘŚĆ 13: Zamiana vsftpd na ProFTPD](#część-13-zamiana-vsftpd-na-proftpd)
14. [CZĘŚĆ 14: Plik konfiguracyjny proftpd.conf](#część-14-plik-konfiguracyjny-proftpdconf)
15. [CZĘŚĆ 15: Chroot, użytkownicy i ograniczenia w ProFTPD](#część-15-chroot-użytkownicy-i-ograniczenia-w-proftpd)
16. [CZĘŚĆ 16: Dostęp anonimowy w ProFTPD](#część-16-dostęp-anonimowy-w-proftpd)
17. [CZĘŚĆ 17: Tryb pasywny i FTPS w ProFTPD](#część-17-tryb-pasywny-i-ftps-w-proftpd)
18. [CZĘŚĆ 18: Logi i diagnostyka ProFTPD](#część-18-logi-i-diagnostyka-proftpd)

**Ścieżka C – Pure-FTPd**

19. [CZĘŚĆ 19: Pure-FTPd – konfiguracja „plik po pliku”](#część-19-pure-ftpd--konfiguracja-plik-po-pliku)
20. [CZĘŚĆ 20: Użytkownicy wirtualni w Pure-FTPd](#część-20-użytkownicy-wirtualni-w-pure-ftpd)

**Wspólne**

21. [CZĘŚĆ 21: SFTP – bezpieczna alternatywa (OpenSSH)](#część-21-sftp--bezpieczna-alternatywa-openssh)
22. [CZĘŚĆ 22: Typowe błędy i jak je naprawić](#część-22-typowe-błędy-i-jak-je-naprawić)
23. [Słownik: vsftpd ↔ ProFTPD ↔ Pure-FTPd](#słownik-vsftpd--proftpd--pure-ftpd)
24. [Ściąga – najważniejsze polecenia](#ściąga--najważniejsze-polecenia)
25. [Zadania do samodzielnego wykonania](#zadania-do-samodzielnego-wykonania)
26. [Rozwiązania](#rozwiązania)

---

## CZĘŚĆ 1: Jak działa FTP

**FTP** (File Transfer Protocol) służy do **przesyłania plików** między klientem a serwerem: pobierania (download), wysyłania (upload), zakładania katalogów, usuwania plików.

```
Klient FTP (FileZilla, ftp, lftp)          Serwer FTP (Debian)
  login: jan, hasło: ****          ──►     vsftpd / ProFTPD / Pure-FTPd
  put raport.txt                   ──►     zapisuje /home/jan/raport.txt
  get cennik.pdf                   ◄──     odsyła plik
```

### Dwa połączenia – sterujące i danych

FTP jest „dziwny” – używa **dwóch** połączeń:

| Połączenie | Port | Do czego |
|------------|------|----------|
| **sterujące** (control) | **21** | polecenia: `USER`, `PASS`, `LIST`, `RETR`… i odpowiedzi serwera |
| **danych** (data) | **20** (aktywny) lub **losowy wysoki** (pasywny) | przesyłanie plików i list katalogów |

### Tryb aktywny i pasywny (pewniak na teście teoretycznym!)

```
TRYB AKTYWNY (active)
  klient:1025  ───────►  serwer:21     (połączenie sterujące)
  klient:1026  ◄───────  serwer:20     (to SERWER łączy się do klienta!)

TRYB PASYWNY (passive, PASV)
  klient:1025  ───────►  serwer:21     (połączenie sterujące)
  klient:1026  ───────►  serwer:40000  (KLIENT łączy się na port podany przez serwer)
```

| | Aktywny | Pasywny |
|--|---------|---------|
| Kto otwiera połączenie danych? | **serwer** (z portu 20) | **klient** (na port z zakresu serwera) |
| Problem | zapora / NAT po stronie **klienta** blokuje połączenie od serwera | trzeba otworzyć **zakres portów** na serwerze |
| Dziś używany | rzadko | **prawie zawsze** (FileZilla, przeglądarki plików) |

> 💡 **Wskazówka:** Objaw „loguje się, ale `ls` wisi i kończy się błędem” = problem z połączeniem **danych** (tryb aktywny/pasywny, zapora, NAT). Logowanie idzie przez port 21, a lista plików już przez drugie połączenie.

### FTP, FTPS, SFTP – nie myl!

| Protokół | Port | Szyfrowanie | Co to jest |
|----------|------|-------------|------------|
| **FTP** | 21 | ❌ brak – hasło leci **otwartym tekstem** | klasyczny FTP |
| **FTPS** (explicit) | 21 | ✅ SSL/TLS (polecenie `AUTH TLS`) | FTP + certyfikat, jak HTTPS dla WWW |
| **FTPS** (implicit) | **990** | ✅ SSL/TLS od początku | starsza odmiana FTPS |
| **SFTP** | **22** | ✅ SSH | **zupełnie inny protokół** – część SSH, nie ma nic wspólnego z serwerami FTP |

> ⚠️ **Uwaga:** SFTP **to nie jest** „FTP z S”. Obsługuje go serwer **OpenSSH**, a nie vsftpd czy ProFTPD (wyjątek: ProFTPD z modułem `mod_sftp`). Patrz Część 21.

### Kody odpowiedzi FTP (warto znać!)

Serwer FTP odpowiada **trzycyfrowymi kodami** – podobnie jak WWW (200, 404…).

| Kod | Znaczenie | Kiedy go zobaczysz |
|-----|-----------|--------------------|
| **220** | serwer gotowy | zaraz po połączeniu (tu jest **baner**) |
| **331** | podaj hasło | po wpisaniu loginu |
| **230** | zalogowano | wszystko OK |
| **530** | logowanie nieudane | złe hasło, użytkownik zablokowany, zła powłoka (shell) |
| **150** / **226** | otwieram połączenie danych / transfer zakończony | przy `ls`, `get`, `put` |
| **227** | wchodzę w tryb pasywny | po `PASV` – serwer podaje IP i port |
| **250** / **257** | operacja OK / katalog utworzony | `cd`, `mkdir` |
| **421** | serwis niedostępny / za dużo połączeń | przekroczony limit klientów |
| **425** | nie można otworzyć połączenia danych | problem z trybem aktywnym/pasywnym, zapora |
| **550** | brak dostępu / brak pliku | złe uprawnienia, brak `write_enable` |
| **553** | nie można zapisać pliku | brak praw zapisu w katalogu |
| **500 OOPS** | błąd vsftpd (komunikat po nim mówi, co jest nie tak) | najczęściej chroot (Część 6) |

### Kto zapisuje pliki?

Inaczej niż w serwerze WWW: przy FTP serwer **przełącza się na zalogowanego użytkownika**. Jeśli loguje się `jan`, to pliki wysłane przez FTP mają właściciela **`jan`**, a Jan może zrobić przez FTP tylko to, na co pozwalają mu **zwykłe uprawnienia** systemu plików.

Większość błędów **550/553** to po prostu brak praw `w` do katalogu.

---

## CZĘŚĆ 2: Przygotowanie – sieć, klienci, użytkownicy testowi

### Sieć w VirtualBox

Tak samo jak przy serwerze WWW:

| Tryb karty | Kiedy |
|------------|-------|
| **Mostkowana karta sieciowa** (Bridged) | serwer widoczny w sieci szkolnej |
| **Karta sieci izolowanej** (Host-only) | serwer widoczny tylko z Twojego komputera-hosta |
| **Sieć wewnętrzna** | serwer Debian + klient Windows w jednej sieci VM |
| NAT | FTP z zewnątrz praktycznie **nie zadziała** (tryb pasywny wymaga wielu przekierowanych portów) |

W przykładach:

```
serwer: 192.168.1.100/24
```

### Klienci FTP na serwerze (tryb tekstowy)

```bash
sudo apt install -y ftp lftp curl
```

**`ftp`** – klasyczny klient, polecenia wpisujesz ręcznie:

```bash
ftp 192.168.1.100
```
```
Name: jan
Password: ****
230 Login successful.
ftp> pwd                 # gdzie jestem na serwerze
ftp> ls                  # lista plików na serwerze
ftp> cd katalog          # zmiana katalogu na serwerze
ftp> lcd /tmp            # zmiana katalogu LOKALNEGO (u klienta)
ftp> !ls                 # lista plików LOKALNYCH
ftp> get plik.txt        # pobierz z serwera
ftp> put raport.txt      # wyślij na serwer
ftp> mget *.txt          # pobierz wiele plików
ftp> mput *.jpg          # wyślij wiele plików
ftp> mkdir nowy          # utwórz katalog na serwerze
ftp> delete plik.txt     # usuń plik na serwerze
ftp> binary              # tryb binarny (dla zdjęć, archiwów – zalecany)
ftp> passive             # przełącz tryb pasywny wł./wył.
ftp> bye                 # wyjście
```

**`lftp`** – wygodniejszy, działa z FTPS i SFTP:

```bash
lftp -u jan 192.168.1.100                           # zapyta o hasło
lftp -u jan,haslo -e "ls; bye" 192.168.1.100        # jedno polecenie i koniec
lftp sftp://jan@192.168.1.100                       # SFTP
```

**`curl`** – szybkie testy w jednej linii (jak `curl -I` przy WWW):

```bash
curl ftp://192.168.1.100/ -u jan:haslo                    # lista plików
curl -O ftp://192.168.1.100/plik.txt -u jan:haslo         # pobierz plik
curl -T raport.txt ftp://192.168.1.100/ -u jan:haslo      # wyślij plik
curl ftp://192.168.1.100/                                 # logowanie anonimowe
curl -v ftp://192.168.1.100/ -u jan:haslo                 # -v = pokaż całą „rozmowę” z serwerem (kody!)
curl -k --ssl-reqd ftp://192.168.1.100/ -u jan:haslo      # FTPS (-k = nie sprawdzaj certyfikatu)
```

> 💡 **Wskazówka:** `curl -v` to Twój najlepszy przyjaciel przy FTP. Widać w nim każde polecenie i każdy kod (`220`, `331`, `230`, `530`…), więc od razu wiesz, na którym etapie coś się psuje.

### Klienci na Windows

| Klient | Uwagi |
|--------|-------|
| **FileZilla** (zalecany) | Host: `192.168.1.100`, Użytkownik, Hasło, Port: `21`. Do FTPS: *Menedżer stron → Szyfrowanie: „Wymagaj jawnego FTP przez TLS”* |
| **WinSCP** | obsługuje FTP, FTPS i **SFTP** |
| **Eksplorator plików** | w pasku adresu: `ftp://192.168.1.100` (zapyta o login) |
| `ftp` w wierszu poleceń (cmd) | ⚠️ obsługuje **tylko tryb aktywny** – często „wisi” na `ls` |

> ⚠️ **Uwaga:** Współczesne przeglądarki (Chrome, Edge, Firefox) **nie obsługują już** adresów `ftp://`. Do testów używaj FileZilli albo Eksploratora plików.

### Użytkownicy testowi

```bash
sudo adduser jan                 # zwykły użytkownik (ma powłokę /bin/bash)
sudo adduser ewa
```

Często zadanie mówi: *„użytkownik ma mieć dostęp **tylko przez FTP**, bez możliwości logowania do systemu”*. Taki użytkownik dostaje powłokę `/usr/sbin/nologin`:

```bash
sudo adduser --shell /usr/sbin/nologin klient
grep klient /etc/passwd          # ...:/home/klient:/usr/sbin/nologin
```

> ⚠️ **Uwaga – pułapka z nologin:** vsftpd (przez PAM) wpuszcza tylko użytkowników, których powłoka jest wpisana w **`/etc/shells`**. `/usr/sbin/nologin` domyślnie **tam nie ma** → `530 Login incorrect`, mimo dobrego hasła. Rozwiązanie w Części 5.

### Plik /etc/ftpusers – czarna lista

```bash
cat /etc/ftpusers
```
```
root
daemon
bin
...
```

Użytkownicy z tego pliku **nigdy** nie zalogują się przez FTP (dotyczy vsftpd i ProFTPD). Dlatego `root` nie może logować się przez FTP – i **tak ma zostać**.

---

# ŚCIEŻKA A – VSFTPD

**vsftpd** (*Very Secure FTP Daemon*) – mały, szybki, nastawiony na bezpieczeństwo. Domyślny wybór na Debianie i najczęściej spotykany na egzaminie.

---

## CZĘŚĆ 3: Instalacja vsftpd

```bash
sudo apt update
sudo apt install -y vsftpd
```

vsftpd uruchamia się **od razu po instalacji** i jest włączony przy starcie systemu.

```bash
sudo systemctl status vsftpd            # active (running)
systemctl is-enabled vsftpd             # enabled
sudo ss -tulpn | grep :21               # nasłuchuje na porcie 21
vsftpd -v                               # wersja (wyświetla się i kończy)
```

Pierwszy test:

```bash
curl -v ftp://localhost/ -u jan:haslo_jana
```

Powinieneś zobaczyć m.in. `220 (vsFTPd 3.0.5)`, `230 Login successful.` i listę plików z katalogu domowego Jana.

> 💡 **Wskazówka:** Domyślnie vsftpd wpuszcza **użytkowników lokalnych** (tylko do odczytu) i **nie wpuszcza** anonimowych. Pakiet utworzył też użytkownika systemowego **`ftp`** z katalogiem domowym **`/srv/ftp`** – przyda się przy dostępie anonimowym.

### Zarządzanie usługą

```bash
sudo systemctl start vsftpd
sudo systemctl stop vsftpd
sudo systemctl restart vsftpd           # po KAŻDEJ zmianie konfiguracji
sudo systemctl enable vsftpd            # start przy uruchomieniu systemu
```

> ⚠️ **Uwaga:** vsftpd **nie ma** polecenia do sprawdzania składni (jak `apache2ctl configtest` czy `nginx -t`). Błąd w konfiguracji zobaczysz dopiero po restarcie:
> ```bash
> sudo systemctl restart vsftpd && systemctl status vsftpd
> ```

---

## CZĘŚĆ 4: Plik konfiguracyjny vsftpd.conf

Cała konfiguracja to **jeden plik**:

```
/etc/vsftpd.conf
```

Zanim cokolwiek zmienisz – kopia:

```bash
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
```

Podgląd aktywnych opcji (bez komentarzy i pustych linii):

```bash
grep -v "^#" /etc/vsftpd.conf | grep -v "^$"
```
```
listen=NO
listen_ipv6=YES
anonymous_enable=NO
local_enable=YES
dirmessage_enable=YES
use_localtime=YES
xferlog_enable=YES
connect_from_port_20=YES
secure_chroot_dir=/var/run/vsftpd/empty
pam_service_name=vsftpd
rsa_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
rsa_private_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
ssl_enable=NO
```

### Składnia – bardzo ważne!

```
opcja=WARTOŚĆ
```

- **bez spacji** wokół `=` (`write_enable = YES` ❌ → `write_enable=YES` ✅),
- **bez spacji na końcu linii**,
- komentarz tylko w **osobnej linii** zaczynającej się od `#`,
- wartości logiczne: `YES` / `NO`.

> ⚠️ **Uwaga:** Spacja na końcu linii albo spacja przy `=` daje błąd w stylu `500 OOPS: bad bool value in config file` i serwer **nie wstanie**. To najczęstszy błąd!

> 💡 **Wskazówka:** Wiele opcji jest już w pliku, tylko **zakomentowanych** (`#write_enable=YES`). Najlepiej **usuń `#`**, zamiast dopisywać drugą taką samą linię na końcu – unikniesz zamieszania, która wartość obowiązuje.

### Najważniejsze opcje (ściągawka)

| Opcja | Znaczenie |
|-------|-----------|
| `listen=YES` / `listen_ipv6=YES` | tryb samodzielny: tylko IPv4 / IPv6 + IPv4 (włącz **jedną** z nich) |
| `listen_port=21` | port nasłuchu (np. `2121`) |
| `local_enable=YES` | logowanie **użytkowników lokalnych** (z `/etc/passwd`) |
| `write_enable=YES` | pozwól **zapisywać** (put, mkdir, delete) |
| `local_umask=022` | prawa nowych plików (022 → pliki `644`, katalogi `755`) |
| `anonymous_enable=YES` | logowanie **anonimowe** (login `anonymous` lub `ftp`) |
| `chroot_local_user=YES` | zamknij użytkowników w katalogu domowym |
| `allow_writeable_chroot=YES` | pozwól na chroot w katalogu z prawem zapisu |
| `userlist_enable=YES` | użyj listy użytkowników (Część 8) |
| `ftpd_banner=...` | tekst powitalny (baner) |
| `max_clients` / `max_per_ip` | limit połączeń ogółem / z jednego IP |
| `local_max_rate` / `anon_max_rate` | limit prędkości (bajty/s) |
| `pasv_min_port` / `pasv_max_port` | zakres portów trybu pasywnego |
| `ssl_enable=YES` | FTPS |
| `xferlog_enable=YES` | logowanie transferów |

Pełna dokumentacja: `man vsftpd.conf`.

---

## CZĘŚĆ 5: Użytkownicy lokalni i zapis plików

### Włączenie zapisu

```bash
sudo nano /etc/vsftpd.conf
```
```
local_enable=YES
write_enable=YES
local_umask=022
```
```bash
sudo systemctl restart vsftpd
```

Test – wysłanie pliku:

```bash
echo "test" > /tmp/test.txt
curl -T /tmp/test.txt ftp://localhost/ -u jan:haslo_jana
ls -l /home/jan/test.txt                # właściciel: jan, prawa: -rw-r--r--
```

> ⚠️ **Uwaga:** Bez `write_enable=YES` dostaniesz **`550 Permission denied`** przy każdej próbie wysłania pliku – nawet do własnego katalogu domowego.

### Jak działa `local_umask`?

`umask` to prawa, które się **odbiera**. Nowy plik startuje od `666`, katalog od `777`:

| `local_umask` | Pliki | Katalogi | Kiedy |
|---------------|-------|----------|-------|
| `077` | `600` (`rw-------`) | `700` | tylko właściciel (domyślne w vsftpd!) |
| `022` | `644` (`rw-r--r--`) | `755` | wszyscy mogą czytać – np. strony WWW w `public_html` |
| `002` | `664` (`rw-rw-r--`) | `775` | grupa też może zapisywać – katalog wspólny |

### Użytkownik tylko do FTP (nologin)

```bash
sudo adduser --shell /usr/sbin/nologin klient
```

vsftpd sprawdza, czy powłoka jest „prawdziwa” (wpisana w `/etc/shells`). Dopisz `nologin`:

```bash
echo "/usr/sbin/nologin" | sudo tee -a /etc/shells
cat /etc/shells
curl ftp://localhost/ -u klient:haslo   # teraz działa
ssh klient@localhost                    # „This account is currently not available.”
```

> 💡 **Wskazówka:** To samo daje `/bin/false`. Na egzaminie użyj tej powłoki, którą podano w treści zadania – i **dopisz ją** do `/etc/shells`.

---

## CZĘŚĆ 6: Chroot – zamknięcie użytkownika w katalogu

Domyślnie zalogowany użytkownik może wpisać `cd /` i **chodzić po całym systemie** (czytać `/etc`, katalogi innych…). **Chroot** sprawia, że jego katalog domowy staje się dla niego `/` – nie wyjdzie wyżej.

```
bez chroot:   ftp> cd /etc   → 250 OK     (widzi cały system!)
z chroot:     ftp> pwd       → "/"        (a to naprawdę /home/jan)
              ftp> cd /etc   → 550 Failed to change directory.
```

### Włączenie chroot dla wszystkich

```
chroot_local_user=YES
```
```bash
sudo systemctl restart vsftpd
curl ftp://localhost/ -u jan:haslo_jana
```

I tu prawie każdy dostaje:

```
500 OOPS: vsftpd: refusing to run with writable root inside chroot()
```

### Dlaczego? I dwa rozwiązania

vsftpd ze względów bezpieczeństwa **nie chce** zamykać użytkownika w katalogu, do którego ten użytkownik ma **prawo zapisu** (a katalog domowy Jana należy do Jana – więc ma).

**Rozwiązanie 1 – szybkie (najczęściej na egzaminie):** pozwól na to w konfiguracji:

```
chroot_local_user=YES
allow_writeable_chroot=YES
```

**Rozwiązanie 2 – „książkowe”:** zabierz użytkownikowi prawo zapisu do katalogu głównego chroot, a do zapisu daj mu podkatalog:

```bash
sudo chmod a-w /home/klient                 # klient NIE może pisać w /home/klient
sudo mkdir /home/klient/pliki
sudo chown klient:klient /home/klient/pliki # ale może w /home/klient/pliki
```

> ⚠️ **Uwaga:** Rozwiązanie 2 stosuj tylko dla użytkowników „tylko-FTP” (nologin). Zwykły użytkownik bez prawa zapisu we własnym katalogu domowym będzie miał problemy po zalogowaniu do systemu (np. nie zapisze historii poleceń).

### Wyjątki – lista chroot

Czasem: *„wszyscy zamknięci w katalogach domowych, **oprócz** użytkownika `admin`”*:

```
chroot_local_user=YES
allow_writeable_chroot=YES
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd.chroot_list
```
```bash
echo "admin" | sudo tee /etc/vsftpd.chroot_list
sudo systemctl restart vsftpd
```

| `chroot_local_user` | Użytkownicy z `chroot_list_file`… |
|---------------------|-----------------------------------|
| `YES` | …są **zwolnieni** z chroot (wszyscy inni zamknięci) |
| `NO` | …są **zamknięci** w chroot (wszyscy inni wolni) |

> 💡 **Wskazówka:** Zapamiętaj: lista chroot zawsze działa **odwrotnie** do ustawienia `chroot_local_user`.

### Dowiązania symboliczne w chroot nie działają!

Użytkownik zamknięty w `/home/jan` **nie zobaczy** zawartości dowiązania `/home/jan/wspolne -> /srv/ftp/wspolne`, bo `/srv` jest „poza jego światem”. Rozwiązanie – **montowanie bind** (Część 9).

---

## CZĘŚĆ 7: Dostęp anonimowy

Anonimowy FTP = każdy może się zalogować loginem **`anonymous`** (albo `ftp`) i **dowolnym hasłem** (zwyczajowo adresem e-mail). Służy do udostępniania plików publicznych (sterowniki, cenniki, materiały).

### Tylko do odczytu

```bash
sudo nano /etc/vsftpd.conf
```
```
anonymous_enable=YES
anon_root=/srv/ftp
no_anon_password=YES
```

| Opcja | Znaczenie |
|-------|-----------|
| `anonymous_enable=YES` | włącz logowanie anonimowe |
| `anon_root=/srv/ftp` | katalog, który anonim widzi jako `/` (anonim jest **zawsze** w chroot) |
| `no_anon_password=YES` | nie pytaj anonima o hasło |

Pliki do pobrania:

```bash
ls -ld /srv/ftp                         # drwxr-xr-x root ftp  – właściciel root, NIE ftp!
sudo mkdir -p /srv/ftp/pub
echo "Cennik 2026" | sudo tee /srv/ftp/pub/cennik.txt
sudo chmod 755 /srv/ftp/pub
sudo chmod 644 /srv/ftp/pub/cennik.txt
sudo systemctl restart vsftpd
```

Test:

```bash
curl ftp://localhost/pub/                       # lista (curl sam loguje się jako anonymous)
curl ftp://localhost/pub/cennik.txt             # treść pliku
```

> ⚠️ **Uwaga:** Anonim widzi tylko pliki **czytelne dla wszystkich** (`r` dla „pozostałych”, np. `644`). Plik z prawami `600` → `550 Failed to open file.`

> ⚠️ **Uwaga:** Katalog `/srv/ftp` **nie może** mieć prawa zapisu dla anonima (użytkownika `ftp`) – inaczej znów `500 OOPS: ... writable root inside chroot()`.

### Anonimowe wysyłanie plików (skrzynka „upload”)

Typowe zadanie: *„anonimowi użytkownicy mogą wysyłać pliki do katalogu `upload`, ale nie mogą ich pobierać”*.

```
anonymous_enable=YES
anon_root=/srv/ftp
no_anon_password=YES
write_enable=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
```

```bash
sudo mkdir /srv/ftp/upload
sudo chown ftp:ftp /srv/ftp/upload      # zapisywać może użytkownik ftp (= anonim)
sudo chmod 755 /srv/ftp/upload
sudo systemctl restart vsftpd

curl -T /tmp/test.txt ftp://localhost/upload/      # wysłanie – OK
curl ftp://localhost/upload/test.txt               # pobranie – 550!
```

Dlaczego nie da się pobrać? Domyślne `anon_umask=077` → wysłane pliki mają prawa `600`, a anonim pobiera tylko pliki czytelne dla wszystkich. Właśnie o to chodziło – **skrzynka na prace**, do której wrzucasz, ale nie podejrzysz cudzych plików.

| Opcja | Pozwala anonimowi |
|-------|-------------------|
| `anon_upload_enable=YES` | wysyłać pliki |
| `anon_mkdir_write_enable=YES` | tworzyć katalogi |
| `anon_other_write_enable=YES` | usuwać i zmieniać nazwy (**zwykle NIE włączaj**) |
| `anon_umask=022` | wysłane pliki będą czytelne dla innych (wtedy można je pobrać) |

> 💡 **Wskazówka:** `write_enable=YES` to „główny wyłącznik” zapisu – bez niego żadna opcja `anon_*_enable` nie zadziała.

### Tylko anonimowi, bez użytkowników lokalnych

```
anonymous_enable=YES
local_enable=NO
```

---

## CZĘŚĆ 8: Kto może się logować – listy użytkowników

### Lista vsftpd – `userlist`

Dwa tryby: **czarna lista** albo **biała lista**.

```bash
sudo nano /etc/vsftpd.conf
```
```
userlist_enable=YES
userlist_file=/etc/vsftpd.userlist
userlist_deny=NO
```
```bash
printf "jan\newa\n" | sudo tee /etc/vsftpd.userlist
sudo systemctl restart vsftpd
```

| `userlist_deny` | Znaczenie |
|-----------------|-----------|
| `YES` (domyślnie) | **czarna lista** – użytkownicy z pliku **NIE** mogą się logować |
| `NO` | **biała lista** – **TYLKO** użytkownicy z pliku mogą się logować |

Test:

```bash
curl ftp://localhost/ -u jan:haslo_jana       # OK
curl ftp://localhost/ -u klient:haslo         # 530 Permission denied.
```

> ⚠️ **Uwaga:** Przy białej liście, jeśli ma działać też **anonimowy** dostęp, dopisz do pliku `anonymous` (i ewentualnie `ftp`).

> 💡 **Wskazówka:** Odmowa z `userlist` następuje **zanim** serwer zapyta o hasło – hasło nie jest nawet wysyłane. Dlatego to lepsze niż samo `/etc/ftpusers`.

### Dwie listy, nie myl ich

| Plik | Kto go czyta | Działanie |
|------|--------------|-----------|
| `/etc/ftpusers` | PAM (vsftpd, ProFTPD) | **zawsze** czarna lista (root, konta systemowe) |
| `/etc/vsftpd.userlist` | vsftpd | biała **lub** czarna – zależnie od `userlist_deny` |

Użytkownik z `/etc/ftpusers` **nie zaloguje się**, nawet jeśli jest na białej liście vsftpd.

---

## CZĘŚĆ 9: Własne katalogi, katalog wspólny, limity, baner

### Inny katalog startowy dla wszystkich – `local_root`

Zadanie: *„po zalogowaniu każdy użytkownik ma trafiać do katalogu `/srv/ftp/dane`”*:

```
local_root=/srv/ftp/dane
```

### Osobny katalog dla każdego użytkownika – `$USER`

Zadanie: *„użytkownik ma trafiać do `/srv/ftp/<login>`”*:

```
local_root=/srv/ftp/$USER
user_sub_token=$USER
chroot_local_user=YES
allow_writeable_chroot=YES
```
```bash
sudo mkdir -p /srv/ftp/jan /srv/ftp/ewa
sudo chown jan:jan /srv/ftp/jan
sudo chown ewa:ewa /srv/ftp/ewa
sudo systemctl restart vsftpd
```

### Ustawienia dla jednego użytkownika – `user_config_dir`

Zadanie: *„użytkownik `klient` ma trafiać do `/srv/ftp/klient` i może tylko czytać, pozostali bez zmian”*:

```
user_config_dir=/etc/vsftpd/users
```
```bash
sudo mkdir -p /etc/vsftpd/users
sudo nano /etc/vsftpd/users/klient      # nazwa pliku = login
```
```
local_root=/srv/ftp/klient
write_enable=NO
```
```bash
sudo mkdir -p /srv/ftp/klient
sudo systemctl restart vsftpd
```

> 💡 **Wskazówka:** W pliku użytkownika możesz nadpisać większość opcji (`local_root`, `write_enable`, `local_max_rate`, `local_umask`…). Opcje, których tam nie ma, biorą się z `/etc/vsftpd.conf`.

### Katalog wspólny dla grupy

Zadanie: *„użytkownicy `jan` i `ewa` mają wspólny katalog `/srv/ftp/wspolne`, w którym oboje mogą zapisywać i edytować pliki”*.

**1. Grupa i katalog z bitem SGID**

```bash
sudo groupadd ftpzespol
sudo usermod -aG ftpzespol jan
sudo usermod -aG ftpzespol ewa
sudo mkdir -p /srv/ftp/wspolne
sudo chown root:ftpzespol /srv/ftp/wspolne
sudo chmod 2775 /srv/ftp/wspolne        # 2 = SGID: nowe pliki dziedziczą grupę ftpzespol
```

**2. Prawa nowych plików – grupa ma móc pisać**

```
local_umask=002
```

**3. Jeśli użytkownicy są w chroot** – dowiązanie (`ln -s`) **nie zadziała**, potrzebne **montowanie bind**:

```bash
sudo mkdir /home/jan/wspolne
sudo mount --bind /srv/ftp/wspolne /home/jan/wspolne
```

Żeby montowanie przetrwało restart – wpis w `/etc/fstab`:

```bash
sudo nano /etc/fstab
```
```
/srv/ftp/wspolne   /home/jan/wspolne   none   bind   0   0
/srv/ftp/wspolne   /home/ewa/wspolne   none   bind   0   0
```
```bash
sudo mkdir -p /home/ewa/wspolne
sudo systemctl daemon-reload
sudo mount -a                           # zamontuj wszystko z fstab (sprawdzenie błędów!)
```

> ⚠️ **Uwaga:** Błąd w `/etc/fstab` może sprawić, że system **nie wystartuje**. Zawsze po edycji wykonaj `sudo mount -a` – jeśli nie ma komunikatu o błędzie, jest dobrze.

### Baner, limity, inny port

```
ftpd_banner=Witaj na serwerze FTP firmy XYZ. Wszystkie operacje sa rejestrowane.
max_clients=10
max_per_ip=2
local_max_rate=102400
anon_max_rate=51200
idle_session_timeout=300
listen_port=2121
```

| Opcja | Znaczenie |
|-------|-----------|
| `ftpd_banner` | tekst wyświetlany przy połączeniu (w kodzie `220`) |
| `max_clients=10` | najwyżej 10 połączeń jednocześnie (kolejne: `421 There are too many connected users`) |
| `max_per_ip=2` | najwyżej 2 połączenia z jednego adresu IP |
| `local_max_rate=102400` | prędkość dla użytkowników lokalnych: 102400 B/s = **100 KB/s** |
| `anon_max_rate=51200` | prędkość dla anonimowych: 50 KB/s |
| `idle_session_timeout=300` | rozłącz po 5 min bezczynności |
| `listen_port=2121` | nasłuchuj na porcie 2121 zamiast 21 |

> 💡 **Wskazówka:** Prędkość podaje się w **bajtach na sekundę**. 1 KB/s = 1024 B/s, więc „limit 200 KB/s” to `204800`.

> ⚠️ **Uwaga:** W banerze unikaj polskich znaków – nie każdy klient pokaże je poprawnie.

Test portu:

```bash
sudo ss -tulpn | grep vsftpd            # :2121
curl ftp://localhost:2121/ -u jan:haslo_jana
ftp localhost 2121                      # w kliencie ftp port podaje się PO SPACJI
```

---

## CZĘŚĆ 10: Tryb pasywny i zapora

Domyślnie w trybie pasywnym vsftpd wybiera **losowy** port powyżej 1024. Jeśli na serwerze działa zapora, trzeba z góry ustalić **zakres** portów i go otworzyć.

```
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
```

Jeśli serwer stoi **za NAT-em** (klient łączy się na inny adres, niż serwer ma na karcie), podaj adres, który serwer ma przekazywać klientom:

```
pasv_address=203.0.113.10
```

### Zapora (ufw)

Debian domyślnie **nie ma** włączonej zapory. Jeśli zadanie jej wymaga:

```bash
sudo apt install -y ufw
sudo ufw allow 22/tcp                   # NAJPIERW SSH, jeśli łączysz się zdalnie!
sudo ufw allow 20:21/tcp                # FTP: dane (aktywny) i sterowanie
sudo ufw allow 40000:40100/tcp          # zakres pasywny
sudo ufw enable
sudo ufw status numbered
```

> ⚠️ **Uwaga:** Zakres portów w `ufw` musi być **taki sam** jak `pasv_min_port`–`pasv_max_port`. Objaw różnicy: logowanie działa, a `ls` kończy się błędem `425` lub przekroczeniem czasu.

### Wyłączenie trybu pasywnego / aktywnego

```
pasv_enable=NO                          # tylko tryb aktywny
port_enable=NO                          # tylko tryb pasywny
```

Test w kliencie `ftp`:

```
ftp> passive
Passive mode: off; fallback to active mode: off.
ftp> ls
```

---

## CZĘŚĆ 11: FTPS – szyfrowanie w vsftpd

Zwykły FTP przesyła login i hasło **otwartym tekstem** – można je podejrzeć programem Wireshark. **FTPS** dodaje szyfrowanie SSL/TLS (tak jak HTTPS dla stron WWW).

### Szybka wersja – certyfikat testowy Debiana

W `/etc/vsftpd.conf` ścieżki do certyfikatu „snakeoil” **już są**. Wystarczy zmienić:

```
ssl_enable=YES
```

### Pełna wersja – własny certyfikat

**1. Certyfikat** (to samo polecenie co przy Apache):

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/vsftpd.key \
    -out /etc/ssl/certs/vsftpd.crt \
    -subj "/C=PL/O=Firma/CN=ftp.firma.local"
sudo chmod 600 /etc/ssl/private/vsftpd.key
```

**2. Konfiguracja** – zamień istniejące linie `rsa_*` i `ssl_enable`, dopisz resztę:

```
ssl_enable=YES
rsa_cert_file=/etc/ssl/certs/vsftpd.crt
rsa_private_key_file=/etc/ssl/private/vsftpd.key
allow_anon_ssl=NO
force_local_logins_ssl=YES
force_local_data_ssl=YES
require_ssl_reuse=NO
```

| Opcja | Znaczenie |
|-------|-----------|
| `ssl_enable=YES` | włącz obsługę SSL/TLS |
| `rsa_cert_file` / `rsa_private_key_file` | certyfikat i klucz prywatny |
| `allow_anon_ssl=NO` | anonimowi bez szyfrowania (ich dane i tak są publiczne) |
| `force_local_logins_ssl=YES` | użytkownicy lokalni **muszą** logować się szyfrowanie |
| `force_local_data_ssl=YES` | przesyłanie plików też **musi** być szyfrowane |
| `require_ssl_reuse=NO` | rozwiązuje problemy części klientów (np. błąd przy `ls` w FileZilli) |

```bash
sudo systemctl restart vsftpd
```

### Test

```bash
curl ftp://localhost/ -u jan:haslo_jana
# 530 Non-anonymous sessions must use encryption.   ← zwykły FTP odrzucony!

curl -k --ssl-reqd ftp://localhost/ -u jan:haslo_jana       # FTPS – działa

lftp -u jan,haslo_jana -e "set ssl:verify-certificate no; ls; bye" localhost
```

**FileZilla:** *Plik → Menedżer stron → Nowa strona*, Protokół: FTP, Szyfrowanie: **„Wymagaj jawnego FTP przez TLS”**. Przy pierwszym połączeniu pojawi się okno z nieznanym certyfikatem – zaakceptuj (certyfikat samopodpisany).

> 💡 **Wskazówka:** „Jawny” FTPS (explicit) = port **21** + polecenie `AUTH TLS`. „Niejawny” (implicit) = port **990**, szyfrowanie od pierwszego bajtu. vsftpd domyślnie robi jawny; niejawny włącza `implicit_ssl=YES` + `listen_port=990`.

---

## CZĘŚĆ 12: Logi i diagnostyka vsftpd

```bash
sudo tail -f /var/log/vsftpd.log                # logowania i transfery na żywo
sudo tail -n 30 /var/log/vsftpd.log
sudo journalctl -u vsftpd -n 30                 # gdy usługa nie startuje
```

Przykładowe linie `vsftpd.log`:

```
Fri Dec  4 10:15:32 2026 [pid 1234] CONNECT: Client "::ffff:192.168.1.20"
Fri Dec  4 10:15:35 2026 [pid 1233] [jan] OK LOGIN: Client "::ffff:192.168.1.20"
Fri Dec  4 10:15:41 2026 [pid 1235] [jan] OK UPLOAD: Client "::ffff:192.168.1.20", "/raport.txt", 1520 bytes, 85.20Kbyte/sec
Fri Dec  4 10:16:02 2026 [pid 1240] [ewa] FAIL LOGIN: Client "::ffff:192.168.1.21"
```

| Fragment | Znaczenie |
|----------|-----------|
| `CONNECT` | ktoś się połączył |
| `OK LOGIN` / `FAIL LOGIN` | udane / nieudane logowanie |
| `OK UPLOAD` / `OK DOWNLOAD` | wysłanie / pobranie pliku |
| `OK MKDIR`, `OK DELETE` | utworzenie katalogu, usunięcie pliku |
| `::ffff:192.168.1.20` | adres IPv4 zapisany w notacji IPv6 (bo `listen_ipv6=YES`) |

Szczegółowy zapis **każdego polecenia** (do szukania trudnych błędów):

```
log_ftp_protocol=YES
```

### Kolejność diagnozy, gdy „nie działa”

```bash
sudo systemctl restart vsftpd           # 1. czy usługa w ogóle wstaje?
systemctl status vsftpd                 # 2. komunikat błędu (np. bad bool value)
sudo ss -tulpn | grep vsftpd            # 3. na jakim porcie nasłuchuje?
curl -v ftp://localhost/ -u jan:haslo   # 4. na którym etapie pada? (kody 220/331/230/530/550)
sudo tail /var/log/vsftpd.log           # 5. co mówi log?
grep -v "^#" /etc/vsftpd.conf | grep -v "^$"   # 6. co NAPRAWDĘ jest włączone?
```

---

# ŚCIEŻKA B – PROFTPD

**ProFTPD** to rozbudowany serwer FTP z konfiguracją wzorowaną na **Apache**: bloki `<Directory>`, `<Limit>`, `<Anonymous>`, `<VirtualHost>`. Jeśli przerobiłeś materiał o Apache – poczujesz się jak w domu.

W tej ścieżce robimy **to samo co w vsftpd**, ale ProFTPD.

---

## CZĘŚĆ 13: Zamiana vsftpd na ProFTPD

Dwa serwery FTP **nie mogą** jednocześnie nasłuchiwać na porcie 21. Opcje (jak przy Apache/nginx):

**Opcja 1 – nowa maszyna wirtualna** (najczystsza).

**Opcja 2 – wyłącz vsftpd, zostaw zainstalowany**

```bash
sudo systemctl disable --now vsftpd     # zatrzymaj i wyłącz z autostartu
sudo ss -tulpn | grep :21               # port 21 musi być WOLNY
```

**Opcja 3 – usuń vsftpd całkowicie**

```bash
sudo apt purge -y vsftpd
sudo apt autoremove -y
```

### Instalacja ProFTPD

```bash
sudo apt update
sudo apt install -y proftpd-core
sudo systemctl status proftpd           # active (running)
systemctl is-enabled proftpd            # enabled
sudo ss -tulpn | grep proftpd           # :21
proftpd -v                              # wersja
curl -v ftp://localhost/ -u jan:haslo_jana 2>&1 | grep 220    # 220 ProFTPD Server (Debian)
```

> 💡 **Wskazówka:** W starszych wersjach Debiana pakiet nazywał się `proftpd-basic` (dziś to tylko nazwa zastępcza). Jeśli instalator zapyta o tryb pracy – wybierz **standalone** (samodzielny).

### Zarządzanie usługą

```bash
sudo systemctl start proftpd
sudo systemctl stop proftpd
sudo systemctl restart proftpd
sudo systemctl reload proftpd
```

---

## CZĘŚĆ 14: Plik konfiguracyjny proftpd.conf

```
/etc/proftpd/
├── proftpd.conf          # główny plik konfiguracyjny
├── modules.conf          # które moduły ładować (LoadModule ...)
├── tls.conf              # FTPS (domyślnie nieużywany)
├── conf.d/               # dodatkowe pliki *.conf (wczytywane automatycznie)
└── ...
```

Logi: `/var/log/proftpd/proftpd.log` i `/var/log/proftpd/xferlog`.

### Test składni – jest!

W przeciwieństwie do vsftpd, ProFTPD ma test konfiguracji:

```bash
sudo proftpd -t
```
```
Checking syntax of configuration file
Syntax check complete.
```

Złota zasada – po każdej zmianie:

```bash
sudo proftpd -t && sudo systemctl restart proftpd
```

### Składnia – jak w Apache

```bash
sudo cp /etc/proftpd/proftpd.conf /etc/proftpd/proftpd.conf.bak
grep -v "^\s*#" /etc/proftpd/proftpd.conf | grep -v "^\s*$"
```

Najważniejsze linie domyślnego pliku:

```apache
Include /etc/proftpd/modules.conf
UseIPv6                 on
ServerName              "Debian"
ServerType              standalone
DefaultServer           on
Port                    21
MaxInstances            30
User                    proftpd
Group                   nogroup
Umask                   022  022
AllowOverwrite          on
TransferLog             /var/log/proftpd/xferlog
SystemLog               /var/log/proftpd/proftpd.log
Include /etc/proftpd/conf.d/
```

- dyrektywa i wartość oddzielone **spacją** (nie `=`),
- **bez średników** na końcu,
- bloki w nawiasach jak w Apache: `<Directory ...> ... </Directory>`,
- komentarz od `#`.

| Dyrektywa | Znaczenie | Odpowiednik w vsftpd |
|-----------|-----------|----------------------|
| `ServerName "Nazwa"` | nazwa serwera (widoczna w banerze `220`) | `ftpd_banner` |
| `Port 21` | port nasłuchu | `listen_port` |
| `MaxInstances 30` | maks. liczba połączeń | `max_clients` |
| `Umask 022 022` | prawa nowych plików i katalogów | `local_umask` |
| `AllowOverwrite on` | można nadpisywać istniejące pliki | – |
| `DefaultRoot ~` | chroot do katalogu domowego | `chroot_local_user=YES` |
| `RequireValidShell off` | wpuszczaj użytkowników z `nologin` | dopisanie do `/etc/shells` |

> 💡 **Wskazówka:** W ProFTPD użytkownicy lokalni **mogą zapisywać od razu** po instalacji – nie trzeba nic jak `write_enable=YES`.

### Własne ustawienia w osobnym pliku

Zamiast edytować długi `proftpd.conf`, możesz dopisywać zmiany w `conf.d/` – plik jest wczytywany automatycznie:

```bash
sudo nano /etc/proftpd/conf.d/szkola.conf
```

> ⚠️ **Uwaga:** Nie ustawiaj tej samej dyrektywy w dwóch miejscach (np. `ServerName` w `proftpd.conf` **i** w `conf.d/`) – łatwo się pogubić, która wartość działa. Na egzaminie bezpieczniej edytować bezpośrednio `proftpd.conf`.

### Baner i komunikat po zalogowaniu

```apache
ServerName              "Serwer FTP firmy XYZ"
ServerIdent             on "Witaj na serwerze FTP firmy XYZ"
DisplayLogin            welcome.msg
```

`ServerIdent` zmienia tekst przy kodzie `220`. `DisplayLogin welcome.msg` wyświetla po zalogowaniu treść pliku `welcome.msg` z katalogu, do którego trafia użytkownik.

---

## CZĘŚĆ 15: Chroot, użytkownicy i ograniczenia w ProFTPD

### Chroot – jedna linia

W `proftpd.conf` odkomentuj:

```apache
DefaultRoot ~
```

```bash
sudo proftpd -t && sudo systemctl restart proftpd
```

> 💡 **Wskazówka:** ProFTPD **nie ma** problemu „writable root inside chroot” – działa od razu, bez odpowiednika `allow_writeable_chroot`.

Warianty:

```apache
DefaultRoot ~                   # wszyscy w katalogach domowych
DefaultRoot ~ !admin            # wszyscy OPRÓCZ użytkownika admin (! = zaprzeczenie)
DefaultRoot ~ ftpzespol         # tylko członkowie grupy ftpzespol
DefaultRoot /srv/ftp/dane       # wszyscy w jednym katalogu (jak local_root)
```

### Użytkownicy z powłoką nologin

```apache
RequireValidShell off
```

> 💡 **Wskazówka:** Zamiast tej dyrektywy możesz – tak jak przy vsftpd – dopisać `/usr/sbin/nologin` do `/etc/shells`. Oba sposoby działają.

### Kto może się logować – `<Limit LOGIN>`

Biała lista (odpowiednik `userlist_deny=NO`):

```apache
<Limit LOGIN>
    AllowUser jan
    AllowUser ewa
    DenyAll
</Limit>
```

> ⚠️ **Uwaga:** Każdy użytkownik w **osobnej** linii `AllowUser`. Zapis `AllowUser jan,ewa` oznacza w ProFTPD „użytkownik, który jest jednocześnie jan **i** ewa” – czyli nikt!

Według grupy:

```apache
<Limit LOGIN>
    AllowGroup ftpzespol
    DenyAll
</Limit>
```

Czarna lista:

```apache
<Limit LOGIN>
    DenyUser klient
</Limit>
```

### Ograniczenie po adresie IP

```apache
<Limit LOGIN>
    Allow from 192.168.1.0/24
    Allow from 127.0.0.1
    DenyAll
</Limit>
```

### Uprawnienia do katalogów – `<Directory>` + `<Limit>`

Katalog **tylko do odczytu**:

```apache
<Directory /srv/ftp/dane>
    <Limit WRITE>
        DenyAll
    </Limit>
</Directory>
```

Grupy poleceń w `<Limit>`:

| Grupa | Obejmuje |
|-------|----------|
| `READ` | pobieranie plików (`RETR`) |
| `WRITE` | wysyłanie, usuwanie, zmiana nazwy, tworzenie/usuwanie katalogów |
| `DIRS` | listowanie i zmiana katalogów (`LIST`, `CWD`…) |
| `ALL` | wszystko |
| `STOR` | samo wysyłanie plików |
| `LOGIN` | logowanie (tylko na poziomie serwera, nie w `<Directory>`) |

Przykład: *„tylko użytkownik `szef` może zapisywać w `/srv/ftp/dane`, reszta tylko czyta”*:

```apache
<Directory /srv/ftp/dane>
    <Limit WRITE>
        AllowUser szef
        DenyAll
    </Limit>
</Directory>
```

### Limity

```apache
MaxInstances            10              # maks. procesów (połączeń) ogółem
MaxClients              10              # maks. zalogowanych klientów
MaxClientsPerHost       2               # maks. z jednego IP
TransferRate RETR,STOR  100             # limit prędkości w KB/s (tu: KILOBAJTY!)
TimeoutIdle             300
```

> ⚠️ **Uwaga:** W vsftpd limit prędkości podajesz w **bajtach/s**, w ProFTPD (`TransferRate`) – w **kilobajtach/s**.

### Inny port

```apache
Port                    2121
```

```bash
sudo proftpd -t && sudo systemctl restart proftpd
sudo ss -tulpn | grep proftpd           # :2121
```

---

## CZĘŚĆ 16: Dostęp anonimowy w ProFTPD

W domyślnym `proftpd.conf` na końcu jest **zakomentowany** blok `<Anonymous ~ftp>`. Najprościej odkomentować go i dostosować – albo wpisać od nowa:

```apache
<Anonymous ~ftp>
    User                ftp
    Group               nogroup
    UserAlias           anonymous ftp
    RequireValidShell   off
    MaxClients          10
    DisplayLogin        welcome.msg

    # wszędzie tylko odczyt
    <Directory *>
        <Limit WRITE>
            DenyAll
        </Limit>
    </Directory>

    # skrzynka upload: można wysłać, nie można pobrać ani przeglądać
    <Directory upload>
        Umask           022  022
        <Limit READ WRITE>
            DenyAll
        </Limit>
        <Limit STOR>
            AllowAll
        </Limit>
    </Directory>
</Anonymous>
```

| Dyrektywa | Znaczenie |
|-----------|-----------|
| `<Anonymous ~ftp>` | konfiguracja anonima; `~ftp` = katalog domowy użytkownika `ftp` (`/srv/ftp`) |
| `User ftp` / `Group nogroup` | z prawami jakiego użytkownika działa anonim |
| `UserAlias anonymous ftp` | login `anonymous` = użytkownik `ftp` |
| `<Directory *>` | dotyczy wszystkich katalogów anonima |

Katalogi (jeśli nie zrobiłeś ich wcześniej przy vsftpd):

```bash
id ftp                                  # czy użytkownik ftp istnieje?
sudo mkdir -p /srv/ftp/pub /srv/ftp/upload
echo "Cennik 2026" | sudo tee /srv/ftp/pub/cennik.txt
sudo chown ftp:nogroup /srv/ftp/upload
sudo proftpd -t && sudo systemctl restart proftpd

curl ftp://localhost/pub/cennik.txt                 # OK
curl -T /tmp/test.txt ftp://localhost/upload/       # OK
curl ftp://localhost/upload/test.txt                # 550 – zabronione
```

> 💡 **Wskazówka:** ProFTPD nie pyta anonima o konkretne hasło – wystarczy cokolwiek (curl sam wysyła adres e-mail). Wymagać e-maila możesz dyrektywą `AnonRequirePassword off` (domyślne) / `on`.

---

## CZĘŚĆ 17: Tryb pasywny i FTPS w ProFTPD

### Tryb pasywny

W `proftpd.conf` odkomentuj i ustaw:

```apache
PassivePorts            40000 40100
MasqueradeAddress       203.0.113.10        # tylko gdy serwer jest za NAT
```

Zapora – identycznie jak w Części 10.

### FTPS

**1. Moduł TLS** – w nowszych Debianach jest w **osobnym pakiecie**:

```bash
sudo apt install -y proftpd-mod-crypto
grep tls /etc/proftpd/modules.conf
```

Jeśli linia jest zakomentowana – usuń `#`:

```apache
LoadModule mod_tls.c
```

**2. Certyfikat** – to samo polecenie co zawsze:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/proftpd.key \
    -out /etc/ssl/certs/proftpd.crt \
    -subj "/C=PL/O=Firma/CN=ftp.firma.local"
sudo chmod 600 /etc/ssl/private/proftpd.key
```

**3. Włącz plik `tls.conf`** – w `proftpd.conf` odkomentuj:

```apache
Include /etc/proftpd/tls.conf
```

**4. Konfiguracja TLS:**

```bash
sudo nano /etc/proftpd/tls.conf
```
```apache
<IfModule mod_tls.c>
    TLSEngine                   on
    TLSLog                      /var/log/proftpd/tls.log
    TLSProtocol                 TLSv1.2 TLSv1.3
    TLSRSACertificateFile       /etc/ssl/certs/proftpd.crt
    TLSRSACertificateKeyFile    /etc/ssl/private/proftpd.key
    TLSRequired                 on
    TLSOptions                  NoSessionReuseRequired
</IfModule>
```

| Dyrektywa | Znaczenie | vsftpd |
|-----------|-----------|--------|
| `TLSEngine on` | włącz TLS | `ssl_enable=YES` |
| `TLSRSACertificateFile` | certyfikat | `rsa_cert_file` |
| `TLSRSACertificateKeyFile` | klucz prywatny | `rsa_private_key_file` |
| `TLSRequired on` | szyfrowanie obowiązkowe | `force_local_*_ssl=YES` |
| `TLSOptions NoSessionReuseRequired` | zgodność z klientami | `require_ssl_reuse=NO` |

```bash
sudo proftpd -t && sudo systemctl restart proftpd
curl ftp://localhost/ -u jan:haslo_jana                     # odrzucone
curl -k --ssl-reqd ftp://localhost/ -u jan:haslo_jana       # działa
```

> ⚠️ **Uwaga:** Jeśli `proftpd -t` zgłasza `Unknown configuration directive 'TLSEngine'` – moduł `mod_tls` nie jest załadowany (brak pakietu `proftpd-mod-crypto` albo zakomentowany `LoadModule`).

---

## CZĘŚĆ 18: Logi i diagnostyka ProFTPD

```bash
ls /var/log/proftpd/
sudo tail -f /var/log/proftpd/proftpd.log       # logowania, błędy
sudo tail -f /var/log/proftpd/xferlog           # transfery plików
sudo journalctl -u proftpd -n 30
```

Przydatne narzędzia ProFTPD:

```bash
ftpwho                                  # kto jest teraz zalogowany i co robi
ftpcount                                # ilu klientów jest połączonych
sudo proftpd -t                         # test składni
proftpd -vv                             # wersja i lista modułów
```

Przykładowe linie:

```
# proftpd.log
2026-12-04 10:15:35,123 debian proftpd[1233] debian (192.168.1.20[192.168.1.20]): USER jan: Login successful.
2026-12-04 10:16:02,456 debian proftpd[1240] debian (192.168.1.21[192.168.1.21]): USER ewa (Login failed): Incorrect password

# xferlog
Fri Dec  4 10:15:41 2026 0 192.168.1.20 1520 /home/jan/raport.txt b _ i r jan ftp 0 * c
```

W `xferlog`: `i` = upload (incoming), `o` = download (outgoing), `jan` = użytkownik, `c` = transfer zakończony (complete).

### Kolejność diagnozy

```bash
sudo proftpd -t                         # 1. składnia (pokazuje plik i NUMER LINII!)
sudo systemctl status proftpd           # 2. czy działa?
sudo ss -tulpn | grep proftpd           # 3. porty
curl -v ftp://localhost/ -u jan:haslo   # 4. kody odpowiedzi
sudo tail /var/log/proftpd/proftpd.log  # 5. log
```

---

# ŚCIEŻKA C – PURE-FTPD

**Pure-FTPd** – prosty i bezpieczny serwer FTP. Jego wyróżnik: **nie ma jednego pliku konfiguracyjnego** – na Debianie każda opcja to **osobny plik** z wartością w środku. Bardzo wygodnie obsługuje **użytkowników wirtualnych** (kont FTP, których nie ma w systemie).

---

## CZĘŚĆ 19: Pure-FTPd – konfiguracja „plik po pliku”

### Instalacja

```bash
sudo systemctl disable --now vsftpd proftpd 2>/dev/null   # zwolnij port 21
sudo apt install -y pure-ftpd
sudo systemctl status pure-ftpd
sudo ss -tulpn | grep :21
```

### Jak wygląda konfiguracja?

```bash
ls /etc/pure-ftpd/conf/
```
```
AltLog  FSCharset  MinUID  NoAnonymous  PAMAuthentication  PureDB  UnixAuthentication
```
```bash
cat /etc/pure-ftpd/conf/NoAnonymous     # yes
cat /etc/pure-ftpd/conf/MinUID          # 1000
```

**Nazwa pliku = nazwa opcji, zawartość pliku = wartość.** Zmiana opcji:

```bash
echo "yes" | sudo tee /etc/pure-ftpd/conf/ChrootEveryone
sudo systemctl restart pure-ftpd
```

Skrypt `pure-ftpd-wrapper` przy starcie usługi czyta te pliki i zamienia je na opcje programu. Podgląd:

```bash
ps aux | grep [p]ure-ftpd               # widać opcje, np. -A (ChrootEveryone)
```

### Najważniejsze opcje

| Plik w `/etc/pure-ftpd/conf/` | Wartość | Znaczenie | vsftpd |
|-------------------------------|---------|-----------|--------|
| `ChrootEveryone` | `yes` | chroot dla wszystkich | `chroot_local_user=YES` |
| `NoAnonymous` | `yes`/`no` | zakaz / zgoda na anonima | `anonymous_enable` |
| `AnonymousCantUpload` | `yes` | anonim tylko czyta | – |
| `MinUID` | `1000` | nie wpuszczaj kont systemowych (UID < 1000) | `/etc/ftpusers` |
| `MaxClientsNumber` | `10` | maks. połączeń | `max_clients` |
| `MaxClientsPerIP` | `2` | maks. z jednego IP | `max_per_ip` |
| `Umask` | `133 022` | umask plików i katalogów | `local_umask` |
| `PassivePortRange` | `40000 40100` | zakres pasywny | `pasv_min_port`/`max_port` |
| `ForcePassiveIP` | `203.0.113.10` | adres za NAT | `pasv_address` |
| `Bind` | `,2121` | port (uwaga na przecinek!) | `listen_port` |
| `TLS` | `0`/`1`/`2` | FTPS: wyłączony / dozwolony / **wymagany** | `ssl_enable` + `force_*` |

> ⚠️ **Uwaga:** Port ustawiasz plikiem **`Bind`** z zawartością `,2121` (przecinek na początku = „na wszystkich adresach”).

### Anonim w Pure-FTPd

```bash
id ftp || sudo useradd -d /srv/ftp -s /usr/sbin/nologin ftp     # anonim = katalog domowy użytkownika ftp
echo "no"  | sudo tee /etc/pure-ftpd/conf/NoAnonymous
echo "yes" | sudo tee /etc/pure-ftpd/conf/AnonymousCantUpload
sudo systemctl restart pure-ftpd
curl ftp://localhost/
```

### FTPS w Pure-FTPd

Pure-FTPd chce certyfikat i klucz w **jednym pliku** `.pem`:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/pure-ftpd.pem \
    -out /etc/ssl/private/pure-ftpd.pem \
    -subj "/C=PL/O=Firma/CN=ftp.firma.local"
sudo chmod 600 /etc/ssl/private/pure-ftpd.pem
echo "2" | sudo tee /etc/pure-ftpd/conf/TLS
sudo systemctl restart pure-ftpd
curl -k --ssl-reqd ftp://localhost/ -u jan:haslo_jana
```

---

## CZĘŚĆ 20: Użytkownicy wirtualni w Pure-FTPd

**Użytkownik wirtualny** = konto FTP, którego **nie ma** w `/etc/passwd`. Nie zaloguje się do systemu (nawet przez SSH), ma tylko login i hasło do FTP. Wszystkie konta wirtualne działają „pod spodem” z uprawnieniami jednego systemowego użytkownika.

```
FTP: login "klient1" ──┐
FTP: login "klient2" ──┼──► systemowy użytkownik ftpuser (pliki należą do niego)
FTP: login "klient3" ──┘
```

### Krok 1 – systemowy użytkownik i grupa „pod spodem”

```bash
sudo groupadd ftpgroup
sudo useradd -g ftpgroup -d /dev/null -s /usr/sbin/nologin ftpuser
id ftpuser                              # uid=1003(ftpuser) – musi być >= MinUID (1000)
```

### Krok 2 – katalogi klientów

```bash
sudo mkdir -p /srv/ftp/klient1 /srv/ftp/klient2
sudo chown -R ftpuser:ftpgroup /srv/ftp/klient1 /srv/ftp/klient2
```

### Krok 3 – konta wirtualne

```bash
sudo pure-pw useradd klient1 -u ftpuser -g ftpgroup -d /srv/ftp/klient1 -m
sudo pure-pw useradd klient2 -u ftpuser -g ftpgroup -d /srv/ftp/klient2 -m
```

| Opcja | Znaczenie |
|-------|-----------|
| `-u ftpuser -g ftpgroup` | z czyimi prawami działa konto |
| `-d /srv/ftp/klient1` | katalog **z chroot** (klient nie wyjdzie wyżej) |
| `-D /srv/ftp/klient1` | katalog **bez** chroot |
| `-m` | od razu zaktualizuj bazę (`pure-pw mkdb`) |
| `-N 100` | limit miejsca: 100 MB |
| `-T 200` / `-t 200` | limit prędkości wysyłania / pobierania (KB/s) |

Konta zapisują się w `/etc/pure-ftpd/pureftpd.passwd`, a serwer czyta z bazy `/etc/pure-ftpd/pureftpd.pdb`.

### Krok 4 – włącz logowanie z bazy PureDB

```bash
cat /etc/pure-ftpd/conf/PureDB          # /etc/pure-ftpd/pureftpd.pdb
sudo ln -s /etc/pure-ftpd/conf/PureDB /etc/pure-ftpd/auth/50pure
ls -l /etc/pure-ftpd/auth/
sudo systemctl restart pure-ftpd
```

> 💡 **Wskazówka:** Pliki w `/etc/pure-ftpd/auth/` to dowiązania z numerami – określają **kolejność** sprawdzania haseł. `50pure` jest przed `65unix` i `70pam`, więc najpierw sprawdzane są konta wirtualne, potem systemowe.

### Krok 5 – test

```bash
curl ftp://localhost/ -u klient1:haslo
curl -T /tmp/test.txt ftp://localhost/ -u klient1:haslo
ls -l /srv/ftp/klient1/                 # właściciel: ftpuser
ssh klient1@localhost                   # nie zadziała – takiego użytkownika nie ma w systemie
```

### Zarządzanie kontami

```bash
sudo pure-pw list                       # lista kont
sudo pure-pw show klient1               # szczegóły konta
sudo pure-pw passwd klient1 -m          # zmiana hasła
sudo pure-pw usermod klient1 -N 50 -m   # zmiana limitu
sudo pure-pw userdel klient2 -m         # usunięcie konta
```

> ⚠️ **Uwaga:** Bez `-m` (albo osobnego `sudo pure-pw mkdb`) zmiany są tylko w pliku tekstowym – serwer ich **nie widzi**.

---

## CZĘŚĆ 21: SFTP – bezpieczna alternatywa (OpenSSH)

**SFTP** to przesyłanie plików przez **SSH** (port **22**). Nie potrzebujesz żadnego serwera FTP – wystarczy **OpenSSH**, który na serwerze zwykle i tak już jest. Wszystko jest szyfrowane, jest tylko **jedno** połączenie (żadnych problemów z trybem pasywnym).

### Najprostsza wersja – działa od razu

```bash
sudo apt install -y openssh-server
sftp jan@localhost
```
```
sftp> pwd
sftp> ls
sftp> put /tmp/test.txt
sftp> get test.txt /tmp/kopia.txt
sftp> mkdir nowy
sftp> bye
```

Polecenia `sftp` są prawie takie same jak w kliencie `ftp`. Z Windows: **WinSCP** lub **FileZilla** (protokół SFTP, port 22).

> ⚠️ **Uwaga:** W tej wersji `jan` może też zalogować się przez SSH do konsoli i chodzić po całym systemie.

### Użytkownicy tylko-SFTP zamknięci w katalogu (chroot)

Zadanie: *„użytkownicy z grupy `sftpusers` mogą tylko przesyłać pliki przez SFTP, bez dostępu do konsoli, zamknięci w `/srv/sftp/<login>`”*.

**1. Grupa i użytkownik**

```bash
sudo groupadd sftpusers
sudo adduser --shell /usr/sbin/nologin --ingroup sftpusers klient
```

**2. Katalogi – tu jest pułapka!**

Katalog chroot dla SSH **musi należeć do roota** i **nikt inny nie może w nim pisać**. Użytkownik dostaje do zapisu **podkatalog**:

```bash
sudo mkdir -p /srv/sftp/klient/pliki
sudo chown root:root /srv/sftp/klient           # właściciel ROOT
sudo chmod 755 /srv/sftp/klient                 # bez prawa zapisu dla innych
sudo chown klient:sftpusers /srv/sftp/klient/pliki
```

To ta sama zasada co w vsftpd („writable root inside chroot”) – tylko że w SSH **nie da się jej wyłączyć**.

**3. Konfiguracja SSH** – dopisz na **samym końcu** pliku:

```bash
sudo nano /etc/ssh/sshd_config
```
```
Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

| Dyrektywa | Znaczenie |
|-----------|-----------|
| `Match Group sftpusers` | poniższe ustawienia dotyczą **tylko** członków grupy |
| `ChrootDirectory /srv/sftp/%u` | zamknij w katalogu (`%u` = login) |
| `ForceCommand internal-sftp` | zamiast konsoli – tylko SFTP |
| `AllowTcpForwarding no` | bez tunelowania przez SSH |

> ⚠️ **Uwaga:** Blok `Match` obowiązuje **do końca pliku** (albo do następnego `Match`). Dlatego wpisuje się go **na samym końcu** `sshd_config` – inaczej „połknie” zwykłe ustawienia, które są pod nim.

**4. Test składni i restart**

```bash
sudo sshd -t                            # brak komunikatu = OK
sudo systemctl restart ssh
```

**5. Test**

```bash
sftp klient@localhost
```
```
sftp> pwd
Remote working directory: /
sftp> cd pliki
sftp> put /tmp/test.txt                 # OK
sftp> cd /etc                           # No such file or directory – chroot działa
```
```bash
ssh klient@localhost                    # „This service allows sftp connections only.”
```

> ⚠️ **Uwaga:** Jeśli przy logowaniu połączenie od razu się zrywa (`Connection closed`), a w `sudo journalctl -u ssh` jest `bad ownership or modes for chroot directory` – katalog `/srv/sftp/klient` (albo któryś wyżej) nie należy do roota lub ma prawo zapisu dla grupy/innych.

### FTP czy SFTP?

| | FTP / FTPS (vsftpd, ProFTPD) | SFTP (OpenSSH) |
|--|------------------------------|----------------|
| Porty | 21 + 20 lub zakres pasywny | tylko **22** |
| Szyfrowanie | tylko z FTPS (certyfikat) | zawsze |
| Anonimowy dostęp | ✓ | ✗ |
| Użytkownicy wirtualni | ✓ (Pure-FTPd, ProFTPD) | ✗ (tylko systemowi) |
| Kiedy | publiczne pliki do pobrania, zadanie egzaminacyjne „serwer FTP” | bezpieczne przesyłanie plików przez administratorów i użytkowników |

---

## CZĘŚĆ 22: Typowe błędy i jak je naprawić

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|-------|------------------------|-----------|
| vsftpd nie startuje, `bad bool value in config file` | spacja przy `=` lub na końcu linii | `grep -n " $\| =\|= " /etc/vsftpd.conf` – usuń spacje |
| `500 OOPS: vsftpd: refusing to run with writable root inside chroot()` | chroot w katalogu z prawem zapisu | `allow_writeable_chroot=YES` lub `chmod a-w` katalogu |
| `530 Login incorrect` przy dobrym haśle | powłoka `nologin` nie jest w `/etc/shells` / użytkownik w `/etc/ftpusers` | dopisz powłokę do `/etc/shells` (vsftpd) lub `RequireValidShell off` (ProFTPD) |
| `530 Permission denied` (vsftpd) | użytkownik nie jest na białej liście / jest na czarnej | sprawdź `userlist_deny` i `/etc/vsftpd.userlist` |
| `530 Non-anonymous sessions must use encryption` | FTPS wymagany, klient łączy się bez szyfrowania | w FileZilli „Wymagaj jawnego FTP przez TLS”, `curl --ssl-reqd -k` |
| `550 Permission denied` przy `put` (vsftpd) | brak `write_enable=YES` | dopisz i zrestartuj |
| `553 Could not create file` | brak prawa `w` do katalogu dla użytkownika | `ls -ld katalog`, popraw `chown`/`chmod` |
| `550 Failed to open file` (anonim) | plik nie jest czytelny dla wszystkich (`600`) | `chmod 644 plik` |
| loguje się, ale `ls` wisi / `425 Can't open data connection` | zapora blokuje tryb pasywny / klient w trybie aktywnym za NAT | ustaw `pasv_min_port`/`max_port` i otwórz je w zaporze; `passive` w kliencie |
| `ls` działa z serwera, a z Windowsa (cmd `ftp`) wisi | `ftp.exe` w Windows obsługuje tylko tryb aktywny | użyj FileZilli lub Eksploratora |
| `421 There are too many connected users` | przekroczony `max_clients` / `max_per_ip` | zwiększ limit lub zamknij inne sesje |
| usługa nie startuje, `Address already in use` | port 21 zajęty przez inny serwer FTP | `sudo ss -tulpn \| grep :21`, wyłącz drugi serwer |
| zmiana w konfiguracji „nic nie daje” | brak restartu / opcja zdublowana niżej w pliku | `systemctl restart`, `grep -n opcja plik` |
| użytkownik w chroot nie widzi katalogu wspólnego | dowiązanie symboliczne prowadzi poza chroot | `mount --bind` + wpis w `/etc/fstab` |
| ProFTPD: `Unknown configuration directive 'TLSEngine'` | brak modułu `mod_tls` | `apt install proftpd-mod-crypto`, `LoadModule mod_tls.c` |
| ProFTPD: `AllowUser jan,ewa` nikogo nie wpuszcza | przecinek = „i”, nie „lub” | każdy użytkownik w osobnej linii `AllowUser` |
| Pure-FTPd: konto wirtualne nie działa | brak `pure-pw mkdb` (lub `-m`) / brak dowiązania `50pure` | `sudo pure-pw mkdb`, sprawdź `/etc/pure-ftpd/auth/` |
| SFTP: połączenie od razu zerwane | katalog chroot nie należy do roota / ma prawo zapisu | `chown root:root`, `chmod 755` katalogu chroot |
| z klienta brak połączenia, a `curl` na serwerze działa | karta VM w trybie NAT / zły IP / zapora | Część 2 i Część 10 |

---

## Słownik: vsftpd ↔ ProFTPD ↔ Pure-FTPd

| Zadanie | vsftpd | ProFTPD | Pure-FTPd |
|---------|--------|---------|-----------|
| Pakiet / usługa | `vsftpd` | `proftpd-core` / `proftpd` | `pure-ftpd` |
| Konfiguracja | `/etc/vsftpd.conf` | `/etc/proftpd/proftpd.conf` | `/etc/pure-ftpd/conf/*` (plik = opcja) |
| Składnia | `opcja=WARTOŚĆ` (bez spacji!) | `Dyrektywa wartość`, bloki `<...>` | wartość w pliku o nazwie opcji |
| Test składni | brak (restart + `status`) | `proftpd -t` | brak (restart + `status`) |
| Logi | `/var/log/vsftpd.log` | `/var/log/proftpd/proftpd.log`, `xferlog` | `journalctl -u pure-ftpd`, `/var/log/pure-ftpd/` |
| Zapis dla lokalnych | `write_enable=YES` | domyślnie włączony | domyślnie włączony |
| Prawa nowych plików | `local_umask=022` | `Umask 022 022` | plik `Umask`: `133 022` |
| Chroot | `chroot_local_user=YES` (+`allow_writeable_chroot=YES`) | `DefaultRoot ~` | plik `ChrootEveryone`: `yes` |
| Wyjątek z chroot | `chroot_list_enable` + lista | `DefaultRoot ~ !admin` | – |
| Wspólny katalog startowy | `local_root=/srv/ftp/dane` | `DefaultRoot /srv/ftp/dane` | konto wirtualne `-d` |
| Anonim | `anonymous_enable=YES`, `anon_root=` | blok `<Anonymous ~ftp>` | plik `NoAnonymous`: `no` |
| Anonim – upload | `anon_upload_enable=YES` | `<Limit STOR> AllowAll` | plik `AnonymousCantUpload`: `no` |
| Biała lista | `userlist_enable=YES`, `userlist_deny=NO` | `<Limit LOGIN> AllowUser ... DenyAll` | – |
| Dostęp po IP | – (zapora) | `<Limit LOGIN> Allow from ...` | – (zapora) |
| Użytkownik z `nologin` | dopisz do `/etc/shells` | `RequireValidShell off` | działa |
| Baner | `ftpd_banner=` | `ServerIdent on "..."` | `FortunesFile` |
| Port | `listen_port=2121` | `Port 2121` | plik `Bind`: `,2121` |
| Limit połączeń | `max_clients`, `max_per_ip` | `MaxClients`, `MaxClientsPerHost` | `MaxClientsNumber`, `MaxClientsPerIP` |
| Limit prędkości | `local_max_rate` (**B/s**) | `TransferRate RETR,STOR` (**KB/s**) | `pure-pw -T/-t` (KB/s) |
| Tryb pasywny | `pasv_min_port`, `pasv_max_port`, `pasv_address` | `PassivePorts`, `MasqueradeAddress` | `PassivePortRange`, `ForcePassiveIP` |
| FTPS | `ssl_enable=YES`, `rsa_cert_file`, `force_local_*_ssl` | `mod_tls`, `TLSEngine on`, `TLSRequired on` | plik `TLS`: `2`, cert w `pure-ftpd.pem` |
| Użytkownicy wirtualni | możliwe, ale trudne (PAM) | `AuthUserFile` + `ftpasswd` | **`pure-pw`** – najprościej |

---

## Ściąga – najważniejsze polecenia

| Kategoria | Polecenie |
|-----------|-----------|
| Instalacja | `apt install vsftpd` / `proftpd-core` / `pure-ftpd` / `openssh-server` |
| Restart + stan | `systemctl restart vsftpd && systemctl status vsftpd` |
| Test składni | `proftpd -t`, `sshd -t` (vsftpd i Pure-FTPd – brak) |
| Port | `ss -tulpn \| grep :21` |
| Wyłącz serwer | `systemctl disable --now vsftpd` |
| Aktywne opcje vsftpd | `grep -v "^#" /etc/vsftpd.conf \| grep -v "^$"` |
| Test FTP | `curl -v ftp://IP/ -u login:haslo` |
| Wysłanie / pobranie | `curl -T plik ftp://IP/ -u ...` / `curl -O ftp://IP/plik -u ...` |
| Test FTPS | `curl -k --ssl-reqd ftp://IP/ -u login:haslo` |
| Test anonima | `curl ftp://IP/` |
| Klient interaktywny | `ftp IP`, `lftp -u login IP`, `sftp login@IP` |
| Użytkownik tylko-FTP | `adduser --shell /usr/sbin/nologin login` + `/etc/shells` |
| Certyfikat | `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ... -out ...` |
| Katalog wspólny | `groupadd`, `usermod -aG`, `chmod 2775`, `mount --bind` |
| Konta wirtualne | `pure-pw useradd login -u ftpuser -d katalog -m` |
| Zapora | `ufw allow 20:21/tcp`, `ufw allow 40000:40100/tcp` |
| Logi | `tail -f /var/log/vsftpd.log`, `/var/log/proftpd/`, `journalctl -u usługa` |

---

## Zadania do samodzielnego wykonania

Wykonaj zadania 1–7 w **vsftpd**. Następnie wykonaj zadanie 8 (ProFTPD), 9 (Pure-FTPd) i 10 (SFTP).

**Zadanie 1 – Instalacja i baner**
Zainstaluj serwer vsftpd. Sprawdź, czy działa, czy uruchamia się automatycznie i na jakim porcie nasłuchuje. Ustaw baner: „Serwer FTP – Twoje imię i nazwisko” (bez polskich znaków). Sprawdź baner poleceniem `curl -v`.

**Zadanie 2 – Użytkownicy lokalni z zapisem i chroot**
- Utwórz użytkowników `adam` i `ewa`.
- Mają móc **wysyłać** pliki przez FTP; nowe pliki mają mieć prawa `644`.
- Każdy ma być **zamknięty** w swoim katalogu domowym.
- Sprawdź: wyślij plik jako `adam`, spróbuj wejść do `/etc`.

**Zadanie 3 – Anonimowy FTP**
- Anonimowi użytkownicy (bez pytania o hasło) mają widzieć katalog `/srv/ftp`.
- W `/srv/ftp/pub` umieść plik `regulamin.txt` – anonim ma móc go **pobrać**.
- Utwórz katalog `/srv/ftp/upload`, do którego anonim może **wysyłać** pliki, ale nie może ich pobierać.

**Zadanie 4 – Biała lista**
Utwórz użytkownika `gosc`. Przez FTP mają móc logować się **tylko** `adam`, `ewa` i anonimowi. `gosc` ma dostać odmowę jeszcze przed podaniem hasła.

**Zadanie 5 – Użytkownik tylko do FTP**
Utwórz użytkownika `klient` bez możliwości logowania do systemu (powłoka `/usr/sbin/nologin`). Po zalogowaniu przez FTP ma trafiać do katalogu `/srv/ftp/klient` i mieć tam **tylko prawo odczytu**. Pozostali użytkownicy – bez zmian.

**Zadanie 6 – Katalog wspólny**
Użytkownicy `adam` i `ewa` mają mieć wspólny katalog `/srv/ftp/projekt`, w którym oboje mogą tworzyć i edytować pliki (także pliki drugiej osoby). Katalog ma być widoczny po zalogowaniu przez FTP jako `projekt` (pamiętaj o chroot!) i ma działać po restarcie systemu.

**Zadanie 7 – Pasywny, limity i FTPS**
- Tryb pasywny na portach `50000–50050`.
- Maksymalnie 5 jednoczesnych połączeń, najwyżej 2 z jednego IP.
- Limit prędkości dla użytkowników lokalnych: **200 KB/s**.
- Użytkownicy lokalni muszą logować się **szyfrowanie** (FTPS, certyfikat samopodpisany dla `ftp.firma.local`, ważny 365 dni). Anonim – bez szyfrowania.
- Sprawdź, że zwykły FTP jest odrzucany, a FTPS działa.

**Zadanie 8 – ProFTPD**
Wyłącz vsftpd (tak, by nie uruchamiał się przy starcie). Zainstaluj ProFTPD i wykonaj **ponownie zadania 1–4** (baner, chroot, anonim z katalogiem `upload`, biała lista). Dodatkowo: logowanie (dla użytkowników lokalnych) dozwolone tylko z sieci `192.168.1.0/24` i z samego serwera.

**Zadanie 9 – Pure-FTPd i użytkownicy wirtualni (dodatkowe)**
Zastąp ProFTPD serwerem Pure-FTPd. Utwórz dwa konta **wirtualne** `firmaA` i `firmaB` z katalogami `/srv/ftp/firmaA` i `/srv/ftp/firmaB` (każde zamknięte w swoim katalogu). Konto `firmaB` ma mieć limit 50 MB. Udowodnij, że użytkownika `firmaA` nie ma w systemie.

**Zadanie 10 – SFTP z chroot**
Bez żadnego serwera FTP skonfiguruj dostęp SFTP dla użytkowników z grupy `sftpusers`: bez dostępu do konsoli, zamknięci w `/srv/sftp/<login>`, z możliwością zapisu w podkatalogu `dane`. Utwórz użytkownika `kasia` i sprawdź działanie.

---

## Rozwiązania

<details>
<summary><b>Zadanie 1</b></summary>

```bash
sudo apt update
sudo apt install -y vsftpd curl ftp
sudo systemctl status vsftpd            # active (running)
systemctl is-enabled vsftpd             # enabled
sudo ss -tulpn | grep vsftpd            # :21
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
sudo nano /etc/vsftpd.conf
```
Odkomentuj i zmień:
```
ftpd_banner=Serwer FTP - Jan Kowalski
```
```bash
sudo systemctl restart vsftpd && systemctl status vsftpd
curl -v ftp://localhost/ 2>&1 | grep 220        # < 220 Serwer FTP - Jan Kowalski
```
</details>

<details>
<summary><b>Zadanie 2</b></summary>

```bash
sudo adduser adam
sudo adduser ewa
sudo nano /etc/vsftpd.conf
```
```
local_enable=YES
write_enable=YES
local_umask=022
chroot_local_user=YES
allow_writeable_chroot=YES
```
```bash
sudo systemctl restart vsftpd
echo "test" > /tmp/test.txt
curl -T /tmp/test.txt ftp://localhost/ -u adam:haslo
ls -l /home/adam/test.txt               # -rw-r--r-- adam adam
ftp localhost
```
```
Name: adam
ftp> pwd                                # "/"
ftp> cd /etc                            # 550 Failed to change directory.
ftp> bye
```
</details>

<details>
<summary><b>Zadanie 3</b></summary>

```bash
sudo nano /etc/vsftpd.conf
```
```
anonymous_enable=YES
anon_root=/srv/ftp
no_anon_password=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
```
(`write_enable=YES` jest już z zadania 2.)
```bash
sudo mkdir -p /srv/ftp/pub /srv/ftp/upload
echo "Regulamin serwera" | sudo tee /srv/ftp/pub/regulamin.txt
sudo chmod 644 /srv/ftp/pub/regulamin.txt
sudo chown ftp:ftp /srv/ftp/upload
ls -ld /srv/ftp                         # właściciel root – bez zapisu dla ftp
sudo systemctl restart vsftpd

curl ftp://localhost/pub/regulamin.txt          # Regulamin serwera
curl -T /tmp/test.txt ftp://localhost/upload/   # OK
curl ftp://localhost/upload/test.txt            # 550 – nie można pobrać
ls -l /srv/ftp/upload/                          # -rw------- ftp ftp test.txt
```
</details>

<details>
<summary><b>Zadanie 4</b></summary>

```bash
sudo adduser gosc
printf "adam\newa\nanonymous\nftp\n" | sudo tee /etc/vsftpd.userlist
sudo nano /etc/vsftpd.conf
```
```
userlist_enable=YES
userlist_file=/etc/vsftpd.userlist
userlist_deny=NO
```
```bash
sudo systemctl restart vsftpd
curl ftp://localhost/ -u adam:haslo     # OK
curl ftp://localhost/                   # OK (anonim)
curl -v ftp://localhost/ -u gosc:haslo 2>&1 | grep 530
# < 530 Permission denied.   – odmowa zaraz po USER, przed PASS
```
</details>

<details>
<summary><b>Zadanie 5</b></summary>

```bash
sudo adduser --shell /usr/sbin/nologin klient
echo "/usr/sbin/nologin" | sudo tee -a /etc/shells
echo "klient" | sudo tee -a /etc/vsftpd.userlist      # bo z zadania 4 mamy białą listę!
sudo mkdir -p /srv/ftp/klient
echo "Faktura 1/2026" | sudo tee /srv/ftp/klient/faktura.txt
sudo mkdir -p /etc/vsftpd/users
sudo nano /etc/vsftpd.conf
```
```
user_config_dir=/etc/vsftpd/users
```
```bash
sudo nano /etc/vsftpd/users/klient
```
```
local_root=/srv/ftp/klient
write_enable=NO
```
```bash
sudo systemctl restart vsftpd
curl ftp://localhost/ -u klient:haslo                       # faktura.txt
curl -T /tmp/test.txt ftp://localhost/ -u klient:haslo      # 550 – tylko odczyt
ssh klient@localhost                    # This account is currently not available.
```
</details>

<details>
<summary><b>Zadanie 6</b></summary>

```bash
sudo groupadd projekt
sudo usermod -aG projekt adam
sudo usermod -aG projekt ewa
sudo mkdir -p /srv/ftp/projekt
sudo chown root:projekt /srv/ftp/projekt
sudo chmod 2775 /srv/ftp/projekt
sudo mkdir /home/adam/projekt /home/ewa/projekt
sudo nano /etc/fstab
```
```
/srv/ftp/projekt   /home/adam/projekt   none   bind   0   0
/srv/ftp/projekt   /home/ewa/projekt    none   bind   0   0
```
```bash
sudo systemctl daemon-reload
sudo mount -a
mount | grep projekt                    # dwa montowania
sudo nano /etc/vsftpd.conf
```
```
local_umask=002
```
```bash
sudo systemctl restart vsftpd
curl -T /tmp/test.txt ftp://localhost/projekt/ -u adam:haslo
ls -l /srv/ftp/projekt/                 # -rw-rw-r-- adam projekt test.txt
curl -T /tmp/test.txt ftp://localhost/projekt/ -u ewa:haslo     # ewa nadpisuje plik adama – OK
```
> Uwaga: po `usermod -aG` nowa grupa działa dopiero w **nowej** sesji – vsftpd tworzy nową sesję przy każdym logowaniu, więc działa od razu.
</details>

<details>
<summary><b>Zadanie 7</b></summary>

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/vsftpd.key \
    -out /etc/ssl/certs/vsftpd.crt \
    -subj "/C=PL/O=Firma/CN=ftp.firma.local"
sudo chmod 600 /etc/ssl/private/vsftpd.key
sudo nano /etc/vsftpd.conf
```
```
pasv_enable=YES
pasv_min_port=50000
pasv_max_port=50050
max_clients=5
max_per_ip=2
local_max_rate=204800
ssl_enable=YES
rsa_cert_file=/etc/ssl/certs/vsftpd.crt
rsa_private_key_file=/etc/ssl/private/vsftpd.key
allow_anon_ssl=NO
force_local_logins_ssl=YES
force_local_data_ssl=YES
require_ssl_reuse=NO
```
(Istniejące linie `rsa_cert_file`, `rsa_private_key_file`, `ssl_enable` – **zamień**, nie dubluj.)
```bash
sudo systemctl restart vsftpd && systemctl status vsftpd
curl ftp://localhost/ -u adam:haslo                     # 530 Non-anonymous sessions must use encryption.
curl -k --ssl-reqd ftp://localhost/ -u adam:haslo       # lista plików
curl ftp://localhost/pub/                               # anonim – bez szyfrowania, OK
curl -v -k --ssl-reqd ftp://localhost/ -u adam:haslo 2>&1 | grep 227   # port z zakresu 50000–50050
```
Jeśli włączona jest zapora:
```bash
sudo ufw allow 20:21/tcp
sudo ufw allow 50000:50050/tcp
```
</details>

<details>
<summary><b>Zadanie 8 – ProFTPD (zadania 1–4 + IP)</b></summary>

**Wyłączenie vsftpd i instalacja**
```bash
sudo systemctl disable --now vsftpd
sudo ss -tulpn | grep :21               # pusto
sudo apt install -y proftpd-core
sudo cp /etc/proftpd/proftpd.conf /etc/proftpd/proftpd.conf.bak
sudo nano /etc/proftpd/proftpd.conf
```

Zmień / odkomentuj / dopisz (poza blokiem `<Anonymous>`):
```apache
ServerName              "Serwer FTP - Jan Kowalski"
ServerIdent             on "Serwer FTP - Jan Kowalski"
Umask                   022  022
DefaultRoot             ~

<Limit LOGIN>
    AllowUser adam
    AllowUser ewa
    AllowUser ftp
    DenyAll
</Limit>
```

Na końcu pliku – anonim:
```apache
<Anonymous ~ftp>
    User                ftp
    Group               nogroup
    UserAlias           anonymous ftp
    RequireValidShell   off

    <Limit LOGIN>
        AllowAll
    </Limit>

    <Directory *>
        <Limit WRITE>
            DenyAll
        </Limit>
    </Directory>

    <Directory upload>
        <Limit READ WRITE>
            DenyAll
        </Limit>
        <Limit STOR>
            AllowAll
        </Limit>
    </Directory>
</Anonymous>
```

Ograniczenie po IP: w jednym bloku `<Limit>` reguły `Allow...` łączą się przez **LUB** (wystarczy, że jedna pasuje), więc „lista użytkowników **i** sieć” najprościej i najpewniej zrobić zaporą:
```bash
sudo apt install -y ufw
sudo ufw allow 22/tcp
sudo ufw allow from 192.168.1.0/24 to any port 21 proto tcp
sudo ufw enable                         # ruch z localhost (127.0.0.1) zapora i tak przepuszcza
```
Jeśli zadanie wymaga **tylko** ograniczenia po IP (bez listy użytkowników), wystarczy blok:
```apache
<Limit LOGIN>
    Allow from 192.168.1.0/24
    Allow from 127.0.0.1
    DenyAll
</Limit>
```

```bash
sudo chown ftp:nogroup /srv/ftp/upload
sudo proftpd -t && sudo systemctl restart proftpd

curl -v ftp://localhost/ 2>&1 | grep 220                   # baner
curl -T /tmp/test.txt ftp://localhost/ -u adam:haslo       # zapis OK
curl ftp://localhost/etc/ -u adam:haslo                    # 550 – chroot
curl ftp://localhost/pub/regulamin.txt                     # anonim – pobranie OK
curl -T /tmp/test.txt ftp://localhost/upload/              # anonim – upload OK
curl ftp://localhost/upload/test.txt                       # 550
curl ftp://localhost/ -u gosc:haslo                        # 530
```
</details>

<details>
<summary><b>Zadanie 9 – Pure-FTPd</b></summary>

```bash
sudo systemctl disable --now proftpd
sudo apt install -y pure-ftpd
echo "yes" | sudo tee /etc/pure-ftpd/conf/ChrootEveryone

sudo groupadd ftpgroup
sudo useradd -g ftpgroup -d /dev/null -s /usr/sbin/nologin ftpuser
sudo mkdir -p /srv/ftp/firmaA /srv/ftp/firmaB
sudo chown -R ftpuser:ftpgroup /srv/ftp/firmaA /srv/ftp/firmaB

sudo pure-pw useradd firmaA -u ftpuser -g ftpgroup -d /srv/ftp/firmaA -m
sudo pure-pw useradd firmaB -u ftpuser -g ftpgroup -d /srv/ftp/firmaB -N 50 -m
sudo ln -s /etc/pure-ftpd/conf/PureDB /etc/pure-ftpd/auth/50pure
sudo systemctl restart pure-ftpd

sudo pure-pw list
sudo pure-pw show firmaB                # Max size: 50 Mb
curl -T /tmp/test.txt ftp://localhost/ -u firmaA:haslo
ls -l /srv/ftp/firmaA/                  # właściciel ftpuser
id firmaA                               # id: „firmaA”: brak takiego użytkownika
grep firmaA /etc/passwd                 # pusto
```
</details>

<details>
<summary><b>Zadanie 10 – SFTP</b></summary>

```bash
sudo apt install -y openssh-server
sudo groupadd sftpusers
sudo adduser --shell /usr/sbin/nologin --ingroup sftpusers kasia
sudo mkdir -p /srv/sftp/kasia/dane
sudo chown root:root /srv/sftp /srv/sftp/kasia
sudo chmod 755 /srv/sftp /srv/sftp/kasia
sudo chown kasia:sftpusers /srv/sftp/kasia/dane
sudo nano /etc/ssh/sshd_config
```
Na **samym końcu**:
```
Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```
```bash
sudo sshd -t && sudo systemctl restart ssh
sftp kasia@localhost
```
```
sftp> pwd                               # /
sftp> put /tmp/test.txt                 # błąd – brak zapisu w /
sftp> cd dane
sftp> put /tmp/test.txt                 # OK
sftp> bye
```
```bash
ssh kasia@localhost                     # This service allows sftp connections only.
ls -l /srv/sftp/kasia/dane/             # test.txt, właściciel kasia
```
</details>

---

*Opracował: Bartosz Bryniarski*
