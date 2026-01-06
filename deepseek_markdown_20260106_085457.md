# 🎯 Mini Lotto Strategia

Zaawansowany system strategii liczbowych dla gry Mini Lotto z lokalną bazą danych w przeglądarce.

![Mini Lotto Strategia](docs/screenshot.png)

## ✨ Funkcjonalności

### 🎲 **Generowanie zestawów**
- Inteligentny algorytm oparty na statystyce ostatnich 30 losowań
- Regulacja proporcji statystyki do rotacji (50-90%)
- Animowane kulki z efektami wizualnymi
- Obrazek strategii po każdym losowaniu

### 📊 **Analiza statystyczna**
- Analiza częstotliwości występowania liczb
- Identyfikacja najsilniejszych par liczbowych
- Śledzenie "świeżych" liczb z ostatnich losowań
- Automatyczna aktualizacja danych co 24h

### 💾 **Lokalna baza danych**
- Zapis wygenerowanych zestawów z metadanymi
- Możliwość przeglądania, usuwania i edycji wpisów
- Eksport/import danych do plików tekstowych
- Ograniczenie do 1000 wpisów (zapobiega przepełnieniu)

### 🎨 **Interfejs użytkownika**
- Responsywny design (komputery, tablety, telefony)
- Motyw złoto-czarny z gradientami
- Animacje i przejścia CSS3
- Ikony Font Awesome
- Pełna dostępność (aria-labels, keyboard navigation)

### 🔒 **Bezpieczeństwo i prywatność**
- Wszystkie dane przechowywane lokalnie w przeglądarce
- Brak połączenia z serwerem (poza obrazkiem tła)
- Brak śledzenia użytkownika
- Możliwość pełnego resetu aplikacji

## 🚀 Jak używać

### Szybki start
1. **Pobierz projekt**
   ```bash
   git clone https://github.com/twoja-nazwa/mini-lotto-strategia.git
   cd mini-lotto-strategia