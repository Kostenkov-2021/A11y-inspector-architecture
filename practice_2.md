# Практическое задание №2 — Проектирование
**Авторы:**
- Костенков Данил  
- Понкратов Николай  
- Сукачева Мария  


## 1. Диаграмма пользовательских сценариев (Use Case Diagram)
Диаграмма описывает верхнеуровневый функционал системы и основные сценарии взаимодействия пользователей с сервисом.

```
@startuml
left to right direction

actor "User" as User
actor "Admin" as Admin

rectangle "Accessibility Service" {

  User --> (Run accessibility check)
  User --> (View check history)
  User --> (Generate report)
  User --> (View results)
  
  (Run accessibility check) --> (Enter URL) : <<include>>
  (Run accessibility check) --> (Analyze page accessibility) : <<include>>
  (Run accessibility check) --> (Save check result) : <<include>>
  (Run accessibility check) --> (Validate URL) : <<include>>
  
  (Analyze page accessibility) --> (Handle analysis errors) : <<extend>>
  (Analyze page accessibility) --> (Detect accessibility issues) : <<include>>
  
  Admin --> (Manage system settings)
  Admin --> (Update accessibility check rules)

}

Admin --|> User
@enduml

```

## 2. Диаграммы последовательностей (Sequence Diagrams)
### 2.1 Сценарий: Проверка доступности веб-страницы

@startuml
actor Пользователь
participant "Web UI" as UI
participant "Backend" as BE
participant "Analyzer" as AN

Пользователь -> UI : Ввод URL
UI -> BE : Отправка URL
BE -> AN : Запуск анализа
AN -> BE : Результаты анализа
BE -> UI : Данные отчёта
UI -> Пользователь : Отображение результатов

@enduml

### 2.2 Сценарий: Формирование отчёта по результатам анализа

@startuml

actor User
participant UI
participant Backend
participant ReportGenerator
database DB

User -> UI : Request report
UI -> Backend : Get check data
Backend -> DB : Load results
DB -> Backend : Results
Backend -> ReportGenerator : Generate report
ReportGenerator -> Backend : Report
Backend -> UI : Report
UI -> User : Show report

@enduml

### 2.3 Workflow: Просмотр истории проверок

@startuml

actor User
participant UI
participant Backend
database DB

User -> UI : Open history
UI -> Backend : Request history
Backend -> DB : Load history
DB -> Backend : History data
Backend -> UI : History list
UI -> User : Display history

@enduml

### 3 Диаграмма классов

```
@startuml

' ====== Вспомогательные типы ======

enum SeverityLevel {
  LOW
  MEDIUM
  HIGH
}

enum CheckStatus {
  PENDING
  COMPLETED
  FAILED
}

enum ReportFormat {
  HTML
  Markdown
  JSON
}

' ====== Классы ======

class User {
  +id: UUID
  +name: String
  +email: String
  +getHistory(): List<AccessibilityCheck>
  +runAccessibilityCheck(url: String): AccessibilityCheck
}

class Admin {
  +updateRules(name: String, description: String, reference: String, severityLevel: SeverityLevel): void
  +manageSystemSettings(): void
}

class AccessibilityCheck {
  +id: UUID
  +url: String
  +createdAt: DateTime
  +status: CheckStatus
  +run(): void
  +generateReport(analyzer: Analyzer): Report
  +checkURL(url: String): Bool
}

class Analyzer <<Domain Service>>{
  +rules: List<AccessibilityRule>
  +analyze(url: String): List<AccessibilityIssue>
}

class AccessibilityRule {
  +id: String
  +name: String
  +description: String
  +reference: String
  +severity: SeverityLevel
  +check(html: String): Optional<AccessibilityIssue>
}

class AccessibilityIssue {
  +code: String
  +description: String
  +severity: SeverityLevel
}

class Report {
  +id: UUID
  +createdAt: DateTime
  +format: ReportFormat
  +reportData: String
}

class HistoryService <<Domain Service>> {
  +getChecks(userId: UUID): List<AccessibilityCheck>
  +clearHistory(userId: UUID): void
}

class Database {
  +save(entity): void
  +load(id: UUID)
}

' ====== Связи ======

User <|-- Admin : is a
User "1" *-- "0..*" AccessibilityCheck : has a
AccessibilityCheck ..> Analyzer : Использует
Analyzer ..> AccessibilityRule : Использует
Admin "1" --> "*" AccessibilityRule : Администрирует
AccessibilityCheck "1" *-- "*" AccessibilityIssue : has a
AccessibilityCheck "1" *-- "1" Report : has a
User ..> HistoryService : Использует
HistoryService ..> Database : Использует
AccessibilityCheck ..> Database : Использует
AccessibilityRule ..> Database : Использует

@enduml
```
