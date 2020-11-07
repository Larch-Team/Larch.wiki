# Witamy na wiki projektu _Larch_!
Larch jest **narzędziem wspomagania dowodzenia** utrzymywanym w silnej formie **Plugin Oriented Programming**. Rozwiązanie to zapewnia możliwość dopasowywania systemu z pomocą pluginów do różnych języków logicznych, metod dowodzenia, konwencji zapisu, a nawet interfejsów użytkownika.

## Podstawy

## Tematy zaawansowane

## Dokumentacja techniczna

### Struktura oprogramowania
Architektura _Larch_ opiera się na zestawie podstawowych obiektów rozmieszczonych w odpowiednich dla nich plikach:
* **Socket** - `pop_engine.py` - obiekt służący do manipulowania oraz przywoływania pluginów z określonej w definicji Socketu klasy
* **Session** - `engine.py` - obiekt reprezentujący jedną instancję działania silnika, posiada pole na dowód i zestaw socketów
* **Tree** - `tree.py` - implementacja drzewa służąca do przechowywania dowodu w trakcie działania programu

### Opisy szczegółowe
* Proces uruchamiania programu
* Narzędzia dostępne do projektowania reguł dowodzenia
