# Wofür ist Buddy gedacht?

> Abgeleitet aus Code und Git-Historie (Stand: Commit `7ad1eca`, April 2026). Es gibt keine
> Produktbeschreibung im Repository; die Aussagen unten sind Schlussfolgerungen aus dem Code
> und sollten von Torben bestätigt oder korrigiert werden.

## Kurzantwort

Buddy ist eine **persönliche Alltags- und Produktivitäts-App für iOS/iPadOS (SwiftUI, deutsche
Oberfläche)**. Sie bündelt Aufgaben, Gewohnheiten, Routinen, Termine, Fristen, Notizen und
Einkaufslisten an einem Ort und begleitet den Nutzer mit einer 3D-Figur („Buddy“), die Tipps,
Morgen-Briefings und Abend-Reviews gibt und zur Erledigung motiviert.

## Zielgruppe (abgeleitet)

Einzelpersonen, die ihren Tag selbst strukturieren möchten – also Alltag, Haushalt und
persönliche Ziele statt Team-Projektmanagement. Hinweise darauf:

- Gewohnheiten und Routinen mit Wiederholungen („Habits“, „RecurringTask“) und Serien-Statistik.
- Geburtstage, Einkaufsliste, Ideen, Notizen – typische Privatleben-Funktionen.
- Die Standardinhalte („Mathe lernen“, „Zimmer aufräumen“, „2L Wasser trinken“) in
  `Buddy/Buddy/Services/DataService.swift` sind Beispiele aus dem privaten Alltag.

## Funktionsbereiche (Code-Befund)

| Bereich | Zweck | Beleg (Auswahl) |
|---|---|---|
| Heute / Startseite | Tagesübersicht, Begrüßung abhängig von Uhrzeit, Motivationsspruch, Fortschritt | `Views/HomeView.swift`, `ViewModels/HomeViewModel.swift` |
| Aufgaben | Aufgaben mit Priorität (Hoch/Mittel/Niedrig), Aufteilen im Assistenten; Modell für Delegiertes vorhanden, aber ohne sichtbare View | `Views/TasksView.swift`, `Views/BuddyAssistantView.swift`, `Models/Task.swift`, `Models/DelegatedItem.swift` |
| Habits & Routinen | Tägliche/wiederkehrende Gewohnheiten, Erledigungsquote | `Views/HabitsView.swift`, `Views/RoutinesView.swift`, `Models/Habit.swift`, `Models/RecurringTask.swift` |
| Termine & Kalender | Termine, Mehrtagesansicht, Kalenderzugriff | `Views/AppointmentsView.swift`, `Views/CalendarView.swift`, `Services/CalendarService.swift` (EventKit) |
| Fristen & Projekte | Deadlines, Projekte | `Views/DeadlinesView.swift`, `Views/ProjectsView.swift` |
| Tagesplanung | Tagesplan, Morgen-Briefing, Abend-Review | `Views/DayPlanView.swift`, `Views/MorningBriefingView.swift`, `Views/EveningReviewView.swift` |
| Notizen, Ideen, Einkauf, Geburtstage | Persönliche Ablagen | `Views/NotesView.swift`, `Views/IdeasView.swift`, `Views/ShoppingView.swift`, `Views/BirthdaysView.swift` |
| Buddy-Figur & Chat | Begleiter-Figur (Mann/Frau, eigener Name), Sprach- und Textchat, Wetter | `Views/BuddyOnboardingView.swift`, `Views/BuddyChatView.swift` |
| Erinnerungen | Lokale Benachrichtigungen (Habit um 10:00, wichtigste Aufgabe um 13:00, Termine) | `Services/SmartReminderService.swift` |
| Statistik | Erledigungen über die Zeit, „oft ausgelassen“ | `Views/StatsView.swift` |
| Speicherung & Synchronisation | Lokal in `UserDefaults`; optional Abgleich über iCloud Key-Value Storage (Schalter in den Einstellungen) | `ViewModels/HomeViewModel.swift`, `Views/SettingsView.swift` |

## Was der Chat **nicht** ist (Code-Befund)

Der Buddy-Chat arbeitet mit **lokaler Schlüsselwort-Logik** (`respond(to:)` in
`Views/BuddyChatView.swift`). Es gibt keinen Aufruf eines Sprachmodells. Einziger Netzwerkzugriff
im Code ist die Wetterabfrage bei open-meteo.com.

## Monetarisierung (unklar)

Es gibt ein Flag `isPro` (AppStorage), einen `ProGateView` und Sperren für Mehrtagesansicht und
Assistent. Ein „Upgrade“-Button setzt das Flag lokal auf `true`. Ob und wie bezahlt werden soll,
ist im Code nicht geregelt (kein StoreKit gefunden).

## Offene Fragen an Torben

- [TODO] Ist Buddy als App für den eigenen Gebrauch, für den App Store oder für beides gedacht?
- [TODO] Soll der Chat langfristig ein echter KI-Assistent werden, oder bleibt er regelbasiert?
- [TODO] Wie soll das Pro-Modell aussehen (Abo über StoreKit, Einmalkauf, oder nur Testfreischaltung)?
- [TODO] Ist die Buddy-Figur Kern des Produkts (Motivation) oder nur Gestaltungselement?
- [TODO] Ist die Zielgruppe eher privat (Alltag, Schule/Studium) oder auch beruflich?

## Annahme für diesen Bericht

Die Einordnung „persönliche Alltags-App mit motivierender Begleiter-Figur, lokal in
UserDefaults gespeichert, optional über iCloud synchronisiert“ wurde aus dem Code abgeleitet, nicht aus einer
Produktbeschreibung. Bei Abweichungen bitte diese Datei entsprechend anpassen.
