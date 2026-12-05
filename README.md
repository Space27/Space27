# Даниил Локосов · Java Backend Developer

Привет! Я – **Java** Backend-разработчик со специализацией на **Spring Boot** и распределённых сервисах. Работал в
инфраструктурных командах **Яндекса** (ERP и Яндекс Аренда): проектировал распределённый семафор (`Redis` +
`PostgreSQL`), внедрял трейсинг (`OpenTelemetry`, `Micrometer` + кастомный `BeanPostProcessor`), поднимал
`CircuitBreaker` для HTTP/gRPC-клиентов и проводил Code Review.

Магистрант **ИТМО** (*ИПКН × VK Education – «Распределённые веб-сервисы»*), выпускник **СПбГЭТУ «ЛЭТИ»**
(кафедра [МОЭВМ](https://github.com/moevm), *«Программная инженерия»*, средний балл 5.0, диплом II степени конкурса
лучших ВКР по теме распределённого контроля лимитов подключений к БД). Ценю чистые, гибкие и поддерживаемые решения.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-daniil--lokosov-0A66C2?style=flat)](https://www.linkedin.com/in/daniil-lokosov/)
[![Email](https://img.shields.io/badge/Email-lokosov.danil%40yandex.ru-4A5568?style=flat)](mailto:lokosov.danil@yandex.ru)

---

## Стек

| Направление                 | Технологии                                                                                                                                |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **Языки**                   | Java 25, Kotlin, SQL, Python, JavaScript / TypeScript, C/C++                                                                              |
| **Фреймворки и библиотеки** | Spring Boot 4, Spring Framework (WebFlux, Security, Data JPA, Kafka), jOOQ, JDBC, Liquibase, Bucket4j, OpenAPI, Temporal, gRPC, ByteBuddy |
| **БД и брокеры**            | PostgreSQL, Redis, MongoDB, Neo4j, Apache Kafka                                                                                           |
| **QA**                      | JUnit 5, Mockito, WireMock, Testcontainers, Sonar                                                                                         |
| **Observability & DevOps**  | OpenTelemetry, Micrometer, Prometheus, Grafana, Docker, Maven, Bazel                                                                      |

---

## Основные проекты

### [Link Tracker (`JavaBackendSpring`)](https://github.com/Space27/JavaBackendSpring)

Личный двухсервисный проект на **Java 21** и **Spring Boot 3** для отслеживания обновлений по ссылкам (**GitHub**,
**StackOverflow**) с уведомлениями в Telegram.

- **Переключаемый слой доступа к БД:** три взаимозаменяемые стратегии (`JdbcClient`, `jOOQ`, `Spring Data JPA`) поверх
  **PostgreSQL 18** + миграции **Liquibase**.
- **Гибридный транспорт:** синхронный HTTP (`WebClient` + `@HttpExchange`) и асинхронный **Apache Kafka**.
- **Устойчивость и наблюдаемость:** Rate Limiting на **Bucket4j**, retry-политики (`fixed` / `linear` / `exponential`),
  **Prometheus**, преднастроенная **Grafana**, трейсинг (`Micrometer` + `Brave`).
- **Инфраструктура и тесты:** multi-stage Docker-образы (layered JAR, `nonroot`, GHCR), GitHub Actions CI,
  **Testcontainers**, WireMock, JUnit 5, Checkstyle.

### [Java Projects (`JavaBackendAutumn`)](https://github.com/Space27/JavaBackendAutumn)

Коллекция личных проектов и системных модулей на **Java 21** с акцентом на многопоточность, производительность и
устройство JVM.

- **Проекты:** многопоточный рендерер фрактального пламени (`ExecutorService`, 16 нелинейных вариаций), CLI-анализатор
  Nginx-логов (`Picocli`, `HttpClient`, Stream API) и **JMH-бенчмарк** (`Direct` vs `LambdaMetafactory` vs
  `MethodHandles` vs `Reflection`).
- **Системные модули:** собственный `FixedThreadPool`, потокобезопасная in-memory БД на `ReadWriteLock`, параллельные
  алгоритмы на `ForkJoinPool`, многопоточный TCP-сервер, кеширующий Dynamic Proxy и runtime-генерация байткода
  (**ByteBuddy + ASM**).

### [Сигналоскоп (`Conquerors-of-the-Wild-osmos/signalscope`)](https://github.com/Conquerors-of-the-Wild-osmos/signalscope)

Хакатонный командный мод на **Java 21** для **Minecraft 1.21.1 · Fabric** по мотивам *Outer Wilds*: рация, пеленгация
игроков и маяков по сигналу, удалённое управление редстоуном
([Releases](https://github.com/Conquerors-of-the-Wild-osmos/signalscope/releases/latest)).

- **Мой вклад:** оптимизация сетевых пакетов, механика блокировщика сигнала и PTT-активации рации, настройка CI/CD и
  Docker Compose стенда.

### Другие командные и веб-проекты

| Проект                                                                               | Роль и суть                                                                                                                                                          | Стек                                                        | Ссылки                                                                                                                              |
|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **[Code Plagiarism Analysis](https://github.com/moevm/mse1h2025-cache)**             | **Team Lead & Reviewer** (проект МОЭВМ -> open-source [OSLL/code-plagiarism](https://github.com/OSLL/code-plagiarism)): внедрение MongoDB-кеширования AST-метаданных | Python, MongoDB, Docker                                     | [Форк](https://github.com/moevm/mse1h2025-cache) · [Upstream](https://github.com/OSLL/code-plagiarism)                              |
| **[Анализатор дипломов](https://github.com/moevm/nosql1h25-reports)**                | **Team Lead & Reviewer** (проект МОЭВМ): сервис анализа `.docx`-дипломов на графовой БД (парсинг, метрики, импорт/экспорт)                | Python, Neo4j, Docker                                       | [Код](https://github.com/moevm/nosql1h25-reports)                                                                                   |
| **[Web & Node.js Projects](https://github.com/Space27/frontend-Node.js-experience)** | Fullstack-симулятор биржи акций, соцсеть с HTTPS-сервером и 2D Canvas-игры                                                                                           | NestJS, Express, React, Vue, Angular, Socket.IO, TypeScript | [Код](https://github.com/Space27/frontend-Node.js-experience) · [Live Demo](https://space27.github.io/frontend-Node.js-experience/) |

*Сейчас в разработке:* командный киберполигон [API Security Lab](https://github.com/Valentin92257/api-security-lab) на
**Java 25** и **Spring Boot 4**.

---

## Топ языков

<picture>
  <source
    media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Space27&layout=compact&langs_count=6&hide=html,css,pug,less,scss&theme=dark_github&locale=ru&disable_animations=true"/>
  <img alt="Наиболее используемые языки" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Space27&layout=compact&langs_count=6&hide=html,css,pug,less,scss&theme=light_github&locale=ru&disable_animations=true"/>
</picture>
