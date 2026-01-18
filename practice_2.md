# Практическое задание №2 — Проектирование
**Авторы:**
- Костенков Данил  
- Понкратов Николай  
- Сукачева Мария  


## 1. Диаграмма пользовательских сценариев (Use Case Diagram)
Диаграмма описывает верхнеуровневый функционал системы и основные сценарии взаимодействия пользователей с сервисом.

@startuml
actor User
actor Admin

rectangle "Accessibility Service" {
  User --> (Enter URL)
  User --> (Run accessibility check)
  User --> (View results)
  User --> (Generate report)
  User --> (View check history)

  Admin --> (Manage system settings)
}

@enduml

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

@startuml

class User {
  id
  name
  email
}

class Admin

class AccessibilityCheck {
  id
  url
  date
  status
}

class Analyzer {
  analyze()
}

class AccessibilityIssue {
  code
  description
  severity
}

class Report {
  id
  createdAt
}

class History {
  getChecks()
}

class Database {
  save()
  load()
}

User "1" -- "*" AccessibilityCheck
AccessibilityCheck "1" -- "*" AccessibilityIssue
AccessibilityCheck "1" -- "1" Report
AccessibilityCheck --> Analyzer
History --> Database
User --> History
Admin --|> User

@enduml



