# Deskito Net: Skaner WiFi LAN

**Skaner sieci WiFi i LAN: mapa urządzeń, otwarte porty, ping, UPnP i WakeOnLAN.**

Kto korzysta z Twojego Wi-Fi? Dlaczego internet zwalnia? Jakie porty otworzył router? Deskito Net daje jasną odpowiedź w kilka sekund na żywej mapie sieci — bez konta, bez chmury i bez reklam.

Deskito Net to lokalny skaner sieci i diagnostyka Wi-Fi zaprojektowany tak, by zrozumiał go każdy, a jednocześnie wystarczająco kompletny dla techników i administratorów IT: wykrywa urządzenia, drukarki, kamery i routery, sprawdza otwarte porty i prosto wyjaśnia każdy wynik.

### Co zyskujesz w 20 sekund

- Żywa mapa sieci: router w centrum, urządzenia pogrupowane według typu, połączenia pewne lub wnioskowane, płynny zoom i podświetlenie nowych urządzeń.
- Kto jest w Wi-Fi i co udostępnia: automatyczne rozpoznawanie typu (PC, telefon, drukarka, kamera, smart home), otwarte porty i banery usług.
- Rzeczy do sprawdzenia: czytelna sygnalizacja (warto wiedzieć / sprawdź) z prostym opisem i zalecanym krokiem.
- Dlaczego nie działa?: 5-etapowa diagnostyka połączenia aż do internetu ze wskazaniem pierwszego błędnego punktu.
- Podgląd routera: inspekcja UPnP tylko do odczytu pod kątem portów wystawionych w internet, podwójnego NAT, CGNAT i pierwszych przeskoków.

### Niezbędne narzędzia sieciowe

- Ping na żywo z wykresem opóźnień i zmienności (jitter), by od razu wykryć słabe lub zatłoczone Wi-Fi.
- Sprawdź adres: zobacz, czy odpowiada, jakie ma otwarte porty i co zwraca jego strona.
- Słownik portów: wpisz numer (np. 3389, 445, 9100), aby od razu poznać jego rolę.
- Wake-on-LAN do zdalnego wybudzania komputera w sieci lokalnej.
- „Czy to ty?”: wydrukuj stronę testową, aby fizycznie rozpoznać drukarkę.

### Zmiany, lokalizacje i raporty offline

- Zatwierdź stan sieci raz: każde nowe urządzenie, otwarty port lub reguła routera pojawi się od razu w Zmianach.
- Oddzielny szyfrowany skarbiec dla każdej lokalizacji (XChaCha20-Poly1305) z kluczami chronionymi przez system.
- Eksport/import chroniony hasłem (.deskitonet) oraz jednoplikowy raport HTML offline z mapą SVG, maskowaniem nazw i opcjonalnym hasłem.

### Ostrożny w sieciach wrażliwych i przemysłowych

- Tryb ostrożny: wolniejsze, cichsze skanowanie z mniejszą liczbą równoczesnych połączeń.
- Opcjonalny tryb przemysłowy (tylko odczyt): rozpoznaje sterowniki PLC i urządzenia Modbus, Siemens S7, EtherNet/IP, OPC UA, BACnet i MQTT bez zapisu ani zmian.

### Częste pytania

**Czy Deskito Net wysyła dane sieciowe do chmury?**
Nie. Brak konta, chmury i śledzenia. Jedynie dwa ostatnie kroki testu internetu (gdy go uruchomisz) wychodzą poza sieć do wybranego celu.

**Czy wymaga uprawnienia lokalizacji GPS?**
Nie. Android ukrywa adresy MAC innych urządzeń, więc Deskito Net rozpoznaje je po nazwach, portach i usługach bez inwazyjnych uprawnień.

**Czy mogę skanować dowolną sieć?**
Nie: skanuj wyłącznie własne sieci lub takie, do których masz wyraźną zgodę.

Część rodziny Deskito (deskito.app): proste aplikacje offline bez konta i chmury. Darmowa do użytku osobistego i edukacyjnego. Prywatność: https://deskito.app/en/privacy/net

---

**Download Deskito Net:** [Windows](https://github.com/deskitoapp/net/releases/latest)

[www.deskito.app](https://www.deskito.app/en/net) · [English](../../README.md)
