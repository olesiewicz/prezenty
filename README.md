# Prezenty

Prosta strona z linkami do rodzinnych list prezentów.

Adres: https://prezenty.olesiewicz.pl

GitHub Pages: gałąź `main`, katalog główny `/`.

DNS: rekord CNAME `prezenty` wskazuje na `olesiewicz.github.io.`.

Plik `index.html` zawiera całą stronę, style i trzy odnośniki. Strona nie zmienia uprawnień dostępu do arkuszy Google.

Główny adres działa bez `www`. Wariant `www.prezenty` przekierowuje przez redirect.pizza na `https://prezenty.olesiewicz.pl/` (301, zachowanie ścieżki i parametrów); jego CNAME powinien wskazywać na `edge.redirect.pizza.`.
