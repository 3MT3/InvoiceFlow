# InvoiceFlow
Invoice processing automation built with n8n, JavaScript, Google Sheets and Gmail
# InvoiceFlow – Automatyzacja obsługi faktur

**InvoiceFlow** to projekt automatyzacji procesu obsługi faktur zbudowany w n8n. Jego celem jest ograniczenie ręcznej pracy, wykrywanie błędów w dokumentach oraz zapobieganie wielokrotnemu rejestrowaniu tych samych faktur.

## Funkcjonalności

- Walidacja poprawności kwot na fakturze.
- Kontrola zgodności: netto + VAT = brutto.
- Automatyczne generowanie klucza identyfikującego fakturę.
- Wykrywanie duplikatów na podstawie numeru faktury i NIP.
- Rejestrowanie poprawnych faktur w Google Sheets.
- Oddzielny rejestr błędnych faktur.
- Oddzielny rejestr wykrytych duplikatów.
- Powiadomienia e-mail o błędach i duplikatach.
- Zabezpieczenie przed ponownym zapisywaniem tej samej faktury w rejestrze duplikatów.

## Technologie

- n8n – automatyzacja procesów.
- Google Sheets – rejestracja i przechowywanie danych.
- Gmail – powiadomienia e-mail.
- JavaScript – logika walidacji i przetwarzania danych.

## Jak działa proces?

1. Workflow pobiera dane faktury testowej.
2. Sprawdza zgodność wartości netto, VAT i brutto.
3. Jeżeli faktura jest poprawna, generuje klucz duplikatu.
4. Sprawdza, czy faktura znajduje się już w rejestrze.
5. Nowa faktura zostaje zapisana w Google Sheets.
6. Wykryty duplikat trafia do osobnego rejestru.
7. Błędna faktura zostaje oznaczona i zarejestrowana.
8. W przypadku błędu lub nowego duplikatu wysyłane jest powiadomienie e-mail.

## Zastosowanie biznesowe

Projekt może wspierać małe i średnie firmy handlowe, które regularnie otrzymują faktury od dostawców.

Możliwe korzyści:
- ograniczenie ręcznej kontroli dokumentów,
- szybsze wykrywanie nieprawidłowości,
- mniejsze ryzyko wielokrotnego rejestrowania faktur,
- uporządkowanie dokumentacji,
- automatyczne informowanie o problemach.

## Status projektu

**MVP – działający prototyp**

Obecna wersja wykorzystuje dane testowe wprowadzane ręcznie.

## Możliwe rozszerzenia

- Automatyczne pobieranie faktur z Gmaila.
- Odczytywanie danych bezpośrednio z plików PDF.
- Integracja z systemem księgowym lub ERP.
- Rozbudowa raportowania i monitorowania błędów.

## English version

InvoiceFlow is an invoice-processing automation prototype built with n8n.

It validates invoice amounts, detects duplicate invoices, stores records in Google Sheets and sends email notifications about errors and duplicates.

**Technologies:** n8n, JavaScript, Google Sheets, Gmail.

**Project status:** Working MVP using manually supplied test data.

## Screenshots

### 1. Workflow overview
![Workflow overview](screenshots/01-workflow-overview.png)

### 2. Invoice validation
![Invoice validation](screenshots/02-invoice-validation.png)

### 3. Duplicate detection
![Duplicate detection](screenshots/03-duplicate-detection.png)

### 4. Invalid invoice
![Invalid invoice](screenshots/04-invalid-invoice.png)
