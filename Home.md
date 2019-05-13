# Opis
Pergamon to proste API służące to przechowywania i pobierania zasobów z wysłanych adresów URL.

## Funkcjonalności
API zostało udokumentowane na [OpenAPI 3.0](https://app.swaggerhub.com/apis-docs/Syemon4/Pergamon/1.0.0)
### Tworzenie zasobu
Podczas tworzenia zasobu metadane są zapisywane w bazie danych, zaś same pliki sa przechowywane w systemi plików z nazwą wygenerowaną przez UUID, aby uniknąć nadpisania już istniejących plików.
Jeżeli zostanie wysłany URL zasobu, który już istnieje w bazie danych to plik zostanie zaaktualizowany (nazwa z systemu pliku nie ulegnie zmianie, zostanie zmieniona jego "oficjalna" nazwa).

