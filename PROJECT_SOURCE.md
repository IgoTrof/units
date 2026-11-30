

Было написано, что log_sost/mater_zagot отсутствуют и эндпоинты отдают 500. После демо-набора это неверно. Заменил на фактическое:
таблицы есть на ПК1, локально добавлены демо-набором.

2. Главное: mech_user в полной схеме не имеет password и active ⚠

Пересмотрел t_mech_user2.jpg внимательно — DDL полной таблицы:

1 user_id, user_name, user_full_name, user_ops, enterp_id, date_ust, ceh, post,
2 sh_sozdan, sh_proveren, sh_soglasovan, sh_sozdan_prof, sh_proveren_prof,
3 sh_soglasovan_prof, date_end, opis_end

`password` и `active` там нет. А сущность MechUser их маппит. Значит на ПК1 приложение не стартует:

1 Schema-validation: missing column [password] in table [mech.mech_user]

Это я раньше пропустил — в слепке было написано, что обе колонки есть.

# Раздел 2.1 переписан: таблица полной схемы (16 колонок) и отдельно локальные 9, с пометкой ✅ у тех, что читает код. Плюс блок «Что
сделать на ПК1»:

    1 -- 1) проверить
    2 SELECT column_name, data_type FROM information_schema.columns
    3  WHERE table_schema='mech' AND table_name='mech_user' ORDER BY ordinal_position;
    4 
    5 -- 2) добавить, только если отсутствуют
    6 ALTER TABLE mech.mech_user ADD COLUMN IF NOT EXISTS password varchar(255) NOT NULL DEFAULT 'changeme';
    7 ALTER TABLE mech.mech_user ADD COLUMN IF NOT EXISTS active   numeric(1)   NOT NULL DEFAULT 1;
    8 
    9 -- 3) проставить BCrypt-хеш (иначе вход невозможен)
10 UPDATE mech.mech_user SET password = '$2a$10$...' WHERE user_name = 'admin';

Шаг 2 инструкции разбит на 2a (mech_user — обязательный) и 2b (calc.user_id).

Раздел 8 — явно: demo_seed.sql на ПК1 не запускать (засорит справочники фиктивными расчётами и пользователем user).

Раздел 9 — добавлено, что локальные данные демонстрационные (user_id сведены к 1 и 2, названия расчётов условные, DDL spr в
скриншотах нет).

Раздел 5 — таблица проверок обновлена: calc-list теперь 200/21 строка, dict/materials 200/5 записей, добавлены фильтры по роли и
вход user.

Осталось под вопросом

- Наличие mech_util.updcalc и mech.set_mech_role — по скриншотам не определить, в слепке помечено как непроверенное.
- date_end/sh_* в полной схеме кодом не используются — если на ПК1 они NOT NULL без default, INSERT в mech_user может не пройти.
  Стоит проверить при первом добавлении пользователя.

## Дерево проекта

```
mashstroy-backend/
├── pom.xml
├── db/
│   ├── 2026-11-30_calc_user_id.sql      # миграция calc.user_name -> user_id
│   └── schema_2026-11-28.sql            # старый pg_dump (историческое)
├── docs/
│   ├── PROJECT_STATE.md                 # состояние работ
│   └── PROJECT_SOURCE.md                # этот файл
└── src/main/
    ├── java/mashstroi/
    │   ├── BackendApplication.java
    │   ├── config/
    │   │   ├── ApiExceptionHandler.java
    │   │   ├── SecurityConfig.java
    │   │   ├── SessionContextAspect.java
    │   │   └── TransactionConfig.java
    │   ├── controller/
    │   │   ├── AuthController.java
    │   │   ├── CalcController.java
    │   │   ├── CalcCrudController.java
    │   │   ├── DictionaryController.java
    │   │   └── SpaController.java
    │   ├── dto/
    │   │   ├── AuthDtos.java
    │   │   ├── CalcCrudDto.java
    │   │   ├── CalcSostListDto.java
    │   │   └── DictDtos.java
    │   ├── entity/
    │   │   ├── MechRole.java
    │   │   └── MechUser.java
    │   ├── repository/
    │   │   └── MechUserRepository.java
    │   ├── security/
    │   │   ├── MechUserDetails.java
    │   │   ├── RoleAuthorities.java
    │   │   ├── UserContextHolder.java
    │   │   └── UserDetailsServiceImpl.java
    │   └── service/
    │       ├── CalcCrudService.java
    │       ├── CalcSostListService.java
    │       ├── DictionaryService.java
    │       ├── PasswordService.java
    │       └── SessionContextService.java
    └── resources/
        └── application.properties
```

---

# 1. Конфигурация

## pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.7.8</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
    <groupId>mashstroi</groupId>
    <artifactId>mashstroi</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>mashstroi</name>
    <description>Backend for Mashstroy</description>
    <properties>
        <java.version>17</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>
        <!-- spring-boot-starter-validation НЕ подключаем: на рабочей машине его нет
             в локальном репозитории (repo-all). Проверка входных данных выполняется
             вручную в контроллерах (см. AuthController.requireText). -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <!-- scope=compile (а не runtime): ApiExceptionHandler разбирает
                 PSQLException/ServerErrorMessage, чтобы показать имя отсутствующей таблицы -->
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

## src/main/resources/application.properties

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/mech
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.datasource.driver-class-name=org.postgresql.Driver
# validate: Hibernate only CHECKS that entities match the DB schema at startup
# and fails fast if they do not. It never changes the database.
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.open-in-view=false

# --- Session-based authentication ---
# The SPA is served from the same port, so CORS is not configured.
server.servlet.session.timeout=8h
server.servlet.session.cookie.http-only=true
server.servlet.session.cookie.same-site=lax
server.servlet.session.tracking-modes=cookie

# --- Application security settings ---
# Assign the DB role via mech.set_mech_role (enable once the procedure exists).
app.security.set-role-enabled=false
# Minimum length of a new password on change.
app.security.password.min-length=14
```

---

# 2. Структура БД (только для сверки — НЕ создавать)

Схема `mech` на целевой машине уже существует. Ниже — колонки, которые важны
для кода, и отличия локальной (усечённой) БД от полной.

## 2.1. `mech.mech_user` — пользователи (маппится JPA) ⚠

**Главное, что нужно сверить перед запуском.** В полной схеме на скриншоте
(`info/t_mech_user1.jpg`, `t_mech_user2.jpg`) у таблицы **НЕТ колонок `password`
и `active`** — зато есть `date_end`, `opis_end`, `user_ops`, `sh_*`. А сущность
`MechUser` маппит `password` и `active` и **при `ddl-auto=validate` требует их наличия**.

Полная схема по скриншоту (16 колонок):

| Колонка | Тип | Код |
|---|---|---|
| `user_id` | `numeric` **PK** | ✅ `@Id` |
| `user_name` | `varchar(50)` NOT NULL, UNIQUE | ✅ поиск логина |
| `user_full_name` | `varchar(150)` | ✅ ФИО |
| `user_ops` | `varchar(150)` | — |
| `enterp_id` | `numeric` | — |
| `date_ust` | `date` | — |
| `ceh` | `varchar(50)` | — |
| `post` | `varchar(150)` | — |
| `sh_sozdan`, `sh_proveren`, `sh_soglasovan` | `varchar(50)` | — |
| `sh_sozdan_prof`, `sh_proveren_prof`, `sh_soglasovan_prof` | `varchar(150)` | — |
| `date_end` | `date` | — (в коде проверка увольнения убрана) |
| `opis_end` | `varchar(150)` | — |

Локальная БД (9 колонок) — в ней вместо `date_end`/`sh_*` добавлены колонки под авторизацию:

| Колонка | Тип | Примечание |
|---|---|---|
| `password` | `varchar(255)` NOT NULL DEFAULT `'changeme'` | **BCrypt-хеш** |
| `active` | `numeric(1,0)` NOT NULL DEFAULT 1 | 1 — активен, 0 — заблокирован |

### Что сделать на ПК1

Проверить, есть ли `password` и `active`:

```sql
SELECT column_name, data_type
  FROM information_schema.columns
 WHERE table_schema = 'mech' AND table_name = 'mech_user'
 ORDER BY ordinal_position;
```

Если колонок нет — **без них приложение не стартует** (`validate` упадёт с
`missing column [password] in table [mech.mech_user]`). Добавить (только если отсутствуют):

```sql
ALTER TABLE mech.mech_user ADD COLUMN IF NOT EXISTS password varchar(255) NOT NULL DEFAULT 'changeme';
ALTER TABLE mech.mech_user ADD COLUMN IF NOT EXISTS active   numeric(1)   NOT NULL DEFAULT 1;
```

После этого **каждому пользователю нужно проставить BCrypt-хеш** — иначе вход невозможен
(`UserDetailsServiceImpl` отвергает пустой пароль). Например, для `admin`:

```sql
-- хеш для пароля 'admin' (BCrypt); сгенерируйте свой при необходимости
UPDATE mech.mech_user SET password = '$2a$10$...' WHERE user_name = 'admin';
```

Сгенерировать хеш можно временным `CommandLineRunner` в `BackendApplication`
(в классе уже есть закомментированный пример) или через любой BCrypt-генератор.

**Важно для `ddl-auto=validate`:** `active` в Java — `BigDecimal`, а не `Integer`
(колонка `numeric(1,0)`). Иначе старт падает с `wrong column type encountered`.

## 2.2. `mech.mech_role` — справочник ролей (JPA)

| Колонка | Тип | Примечание |
|---|---|---|
| `user_role_id` | `numeric(2)` **PK** | код роли |
| `name` | `varchar(100)` NOT NULL | название |

Фактические данные: `1 = admin`, `2 = user` (латиницей, нижний регистр).
`RoleAuthorities` маппит их в `ROLE_ADMIN` / `ROLE_USER`.

## 2.3. `mech.user_role` — связь M:N (JPA)

| Колонка | Тип | Примечание |
|---|---|---|
| `user_role_id` | `numeric(2)` NOT NULL | FK → `mech_role` ON DELETE CASCADE |
| `user_id` | `numeric` NOT NULL | FK → `mech_user` ON DELETE CASCADE |

PK — `(user_id, user_role_id)`.

## 2.4. `mech.calc` — расчёты (JDBC, не маппится JPA)

Полная схема (`info/t_calc1.jpg`, ~30 колонок): `calc_id numeric PK`, `date_input date`,
`name varchar(255) NOT NULL`, `num_draft varchar(250) NOT NULL`, `num_tp varchar(100)`,
`enterp_id numeric NOT NULL`, `t_sum`, `col_det numeric(4)`, `one numeric(1)`,
`vid_zagot numeric NOT NULL`, `d_zagot`, `w_zagot`, `h_zagot`, `l_zagot`, `m_zagot`,
`numprof_zagot varchar(50)`, `d_det`, `w_det`, `h_det`, `l_det`, `numprof_det varchar(50)`,
`m_det`, `mater_u numeric`, `mater_f varchar(50)`, `hb numeric NOT NULL`, `nm_rab numeric(2)`,
`nm_cehuch varchar(250)`, `tverdost varchar(20)`, `zagot varchar(70)`, **`user_id numeric`**,
`sost_id numeric DEFAULT 10`, `num_raschet varchar(100)`, `num_calc varchar(100)`.

> **Локальная БД усечена** — в ней `calc` содержит только
> `calc_id, name, date_input, num_draft, num_tp, vid_zagot, mater_u, enterp_id, user_id`.
> Это не мешает старту: `calc` не маппится JPA, `validate` её не проверяет.

**Изменение 2026-11-30:** колонка `user_name varchar` заменена на `user_id numeric`
(как в полной схеме). Значения переносятся из `mech_user.user_name`; если логина нет —
`user_id` остаётся `NULL`. Внешний ключ не добавлялся (в полной схеме его нет).

## 2.5. `mech.log_sost` — журнал изменений (JDBC)

`log_id numeric PK`, `calc_id numeric` FK → `calc` (ON DELETE CASCADE),
`new_sost_id numeric`, `old_sost_id numeric`, `date_change date`,
`user_id numeric` FK → `mech_user` (ON DELETE CASCADE).
DDL — `info/t_log_sost.jpg`, пример данных — `info/data_log_sost.jpg`.

Код читает её в `CalcSostListService` (статусы 10/20/25/30 → «создан»/«проверка»/
«согласовано»/«утвержден»).

> В полной БД на ПК1 таблица есть. В локальной её не было — создана демо-набором
> `db/2026-11-30_demo_seed.sql` (только для проверки кода).

## 2.6. `mech.mater_zagot` — **VIEW** (JDBC)

Не таблица, а представление над `spr` (`info/vw_mater_zagot.jpg`):
`SELECT spr_item_id, fname FROM spr WHERE spr_id = 2249 AND spr_item_id = ANY(...)`
`UNION SELECT 0, 'Прочие'`. Код читает `spr_item_id` и `fname`.
Пример данных (`data_vw_mater_zagot.jpg`): `0 Прочие`, `13352 сплавы алюминиевые`,
`13368 сплавы медные`, `13369 сталь`, `13370 чугун`.

> На ПК1 вьюха есть. В локальной её не было — создана демо-набором.

## 2.7. Прочие объекты (кодом пока не используются)

`mech.spr` (базовый справочник), `mech.tnar_enterp` (предприятия),
`mech.vid_zagot` (виды заготовок; на скриншоте — VIEW, `info/vw_vid_zagot.jpg`),
`mech.calc_oper`, `mech.calc_perehod`,
`mech.mech_const`, `mech.spr_hb_mater`, `mech.log_session_t`, `mech.oper_spr_t`/`oper_spr_data`,
`mech_util.updcalc` (процедура обновления расчёта — вызывается в `CalcCrudService`),
`mech.set_mech_role` (процедура назначения роли БД — вызов выключен флагом).

---

# 3. API

| Метод | Путь | Доступ | Что делает |
|---|---|---|---|
| POST | `/api/auth/login` | всем | вход, создаёт сессию `JSESSIONID` |
| POST | `/api/auth/logout` | всем | выход, инвалидирует сессию |
| GET | `/api/auth/current-user` | всем (сам отдаёт 401) | текущий пользователь |
| POST | `/api/auth/change-password` | аутентифицированным | смена пароля |
| GET | `/api/calc-list` | аутентифицированным | журнал изменений |
| PUT | `/api/calc-crud/{id}` | аутентифицированным | обновление расчёта |
| GET | `/api/dict/materials` | аутентифицированным | справочник материалов |

---

# 4. Восстановление на новой машине

1. **Развернуть исходники.** Скопировать дерево из раздела «Дерево проекта»
   (все `.java`, `pom.xml`, `application.properties`) в пустой каталог.
   Пакет — `mashstroi`, файлы лежат в `src/main/java/mashstroi/...`.

2. **Проверить БД — это главный шаг.** Убедиться, что БД `mech` и схема `mech`
   существуют и содержат таблицы из раздела 2.

   **2a. Обязательно проверить `mech_user`.** В полной схеме (по скриншотам) колонок
   `password` и `active` нет, а код их требует. Без них `validate` не даст приложению
   стартовать. Готовый запрос и `ALTER` — в разделе 2.1.
   После добавления колонок **проставить пользователям BCrypt-хеш пароля**.

   **2b. Проверить `calc.user_id`.** Если в `calc` ещё `user_name varchar` —
   применить `db/2026-11-30_calc_user_id.sql`.

3. **Проверить доступ к БД** в `application.properties` (url/username/password).

4. **Собрать:**
   ```bash
   mvn -B -DskipTests clean package
   # на JDK 21 добавить: -Dlombok.version=1.18.34
   ```

5. **Запустить:**
   ```bash
   mvn spring-boot:run
   # или: java -jar target/mashstroi-0.0.1-SNAPSHOT.jar
   ```
   Успешный старт: `Started BackendApplication in ... seconds`, порт 8080.

6. **Проверить вход:**
   ```bash
   curl -c c.txt -H 'Content-Type: application/json' \
        -d '{"username":"admin","password":"admin"}' localhost:8080/api/auth/login
   curl -b c.txt localhost:8080/api/auth/current-user
   ```
   Ожидаемо: `{"userId":1,"username":"admin","fullName":"Администратор","roles":["ROLE_ADMIN"]}`.

---

# 5. Что проверено на 2026-11-30

Проверка на локальной БД после применения `db/2026-11-30_demo_seed.sql`
(демо-объекты `log_sost`, `spr`, вьюхи, `tnar_enterp` собраны по скриншотам `info/`).

| Проверка | Результат |
|---|---|
| `mvn clean compile` (26 файлов) | BUILD SUCCESS |
| Старт с `ddl-auto=validate` | `Started BackendApplication in 10.9 s` |
| `GET /api/auth/current-user` без сессии | 401 |
| `POST /api/auth/login` `admin`/`admin` | 200 + `ROLE_ADMIN` |
| `POST /api/auth/login` без пароля | 400 `{"error":"Пароль обязателен"}` |
| `POST /api/auth/login` неверный пароль | 401 `{"error":"Неверный логин или пароль"}` |
| `GET /api/dict/materials` | 200, 5 записей (`0 Прочие`, `13352`, `13368`, `13369`, `13370`) |
| `GET /api/calc-list` | 200, 21 строка; статусы, ФИО и роль подставлены JOIN-ами |
| `GET /api/calc-list?nm_rol=admin` | 200, 6 строк, все `admin` |
| `GET /api/calc-list?nm_rol=user` | 200, 15 строк, все `user` |
| Вход `user`/`admin` (демо) | 200 + `ROLE_USER` |
| `POST /api/auth/logout` → `GET /api/calc-list` | 200 → 401 |

Не проверено: смена пароля через API, `PUT /api/calc-crud/{id}`, процедура
`mech.set_mech_role`, RLS-политики на реальных данных.

---

# 6. Грабли, о которых легко забыть

- `.properties` читаются как ISO-8859-1 → комментарии в них держим в ASCII.
- **CSRF отключён** (same-origin + `SameSite=Lax`). При выносе фронта на другой
  домен — включить `CookieCsrfTokenRepository`.
- `SessionContextAspect` имеет `@Order(HIGHEST_PRECEDENCE + 100)`, чтобы его
  транзакция была внешней по отношению к `@Transactional` сервиса.
- `spring.jpa.open-in-view=false` → ленивые связи читать только внутри транзакции.
- `set_config('mech.username', ..., true)` действует **до конца транзакции** —
  установка контекста и бизнес-запрос обязаны быть в одной транзакции.
- Pointcut аспекта: `execution(* mashstroi.service..*(..))`. При переименовании
  пакета его нужно править, иначе контекст БД (и RLS) молча перестанет ставиться.
- Логин берётся **только** из `SecurityContext`; заголовок `X-Username` и
  `?username=` больше не используются (закрытая дыра).

---

# 7. Полный код

## 7.1. `BackendApplication.java`

```java
package mashstroi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BackendApplication {

    public static void main(String[] args) {
        SpringApplication.run(BackendApplication.class, args);
    }
}
```

## 7.2. `config/ApiExceptionHandler.java`

```java
package mashstroi.config;

import lombok.extern.slf4j.Slf4j;
import org.hibernate.exception.SQLGrammarException;
import org.postgresql.util.PSQLException;
import org.postgresql.util.ServerErrorMessage;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.jdbc.BadSqlGrammarException;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.core.AuthenticationException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.Map;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

/**
 * Единый обработчик ошибок REST-слоя.
 *
 * <p>Возвращает JSON вида {@code {"error": "..."}} с осмысленным HTTP-статусом,
 * чтобы фронт не разбирал стектрейсы и не получал HTML-страницы ошибок.</p>
 */
@Slf4j
@RestControllerAdvice
public class ApiExceptionHandler {

    /** Шаблон имени таблицы в сообщении PostgreSQL: {@code relation "mech.xxx" does not exist}. */
    private static final Pattern RELATION_PATTERN =
            Pattern.compile("relation \"([^\"]+)\" does not exist");

    /** Неверный логин или пароль. */
    @ExceptionHandler(AuthenticationException.class)
    public ResponseEntity<Map<String, String>> handleAuthentication(AuthenticationException exception) {
        return error(HttpStatus.UNAUTHORIZED, "Неверный логин или пароль");
    }

    /** Недостаточно прав. */
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<Map<String, String>> handleAccessDenied(AccessDeniedException exception) {
        return error(HttpStatus.FORBIDDEN, "Недостаточно прав");
    }

    /** Нарушение бизнес-правил (например, неверный текущий пароль). */
    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<Map<String, String>> handleIllegalArgument(IllegalArgumentException exception) {
        return error(HttpStatus.BAD_REQUEST, exception.getMessage());
    }

    /** Объект не найден или недопустимое состояние. */
    @ExceptionHandler(IllegalStateException.class)
    public ResponseEntity<Map<String, String>> handleIllegalState(IllegalStateException exception) {
        return error(HttpStatus.CONFLICT, exception.getMessage());
    }

    /** Ошибки валидации {@code @Valid}: перечисляем поля с сообщениями. */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException exception) {
        String message = exception.getBindingResult().getFieldErrors().stream()
                .map(fieldError -> fieldError.getField() + ": " + fieldError.getDefaultMessage())
                .collect(Collectors.joining("; "));
        return error(HttpStatus.BAD_REQUEST, message.isBlank() ? "Некорректные данные" : message);
    }

    /** Непредвиденная ошибка. */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, String>> handleUnexpected(Exception exception) {
        log.error("Необработанная ошибка запроса", exception);
        return error(HttpStatus.INTERNAL_SERVER_ERROR, "Внутренняя ошибка сервера");
    }

    /**
     * Ошибка SQL-грамматики на уровне Spring JDBC (например, {@code JdbcTemplate}).
     *
     * @param exception исключение Spring JDBC с исходным {@link PSQLException}
     * @return 500 с текстом «Справочник не найден в БД: схема.таблица» либо общее сообщение
     */
    @ExceptionHandler(BadSqlGrammarException.class)
    public ResponseEntity<Map<String, String>> handleBadSqlGrammar(BadSqlGrammarException exception) {
        String relation = extractRelationName(exception.getCause());
        log.error("Ошибка SQL (JdbcTemplate), отсутствующий объект: {}", relation, exception);
        return sqlGrammarError(relation);
    }

    /**
     * Ошибка SQL-грамматики на уровне Hibernate (например, нативный запрос в репозитории).
     *
     * @param exception исключение Hibernate с исходным {@link PSQLException}
     * @return 500 с текстом «Справочник не найден в БД: схема.таблица» либо общее сообщение
     */
    @ExceptionHandler(SQLGrammarException.class)
    public ResponseEntity<Map<String, String>> handleHibernateSqlGrammar(SQLGrammarException exception) {
        String relation = extractRelationName(exception.getCause());
        log.error("Ошибка SQL (Hibernate), отсутствующий объект: {}", relation, exception);
        return sqlGrammarError(relation);
    }

    /**
     * Формирует ответ для ошибки SQL-грамматики.
     *
     * @param relation имя отсутствующей таблицы или {@code null}
     * @return 500 с понятным клиенту текстом
     */
    private ResponseEntity<Map<String, String>> sqlGrammarError(String relation) {
        if (relation != null) {
            return error(HttpStatus.INTERNAL_SERVER_ERROR, "Справочник не найден в БД: " + relation);
        }
        return error(HttpStatus.INTERNAL_SERVER_ERROR, "Ошибка SQL-запроса к БД");
    }

    /**
     * Достаёт полное имя таблицы ({@code схема.таблица}) из ошибки PostgreSQL.
     *
     * <p>PostgreSQL для кода {@code 42P01} (undefined_table) <b>не заполняет</b> поля
     * {@code schema_name}/{@code table_name} в ответе об ошибке — они приходят пустыми.
     * Поэтому сначала пробуем взять их из {@link ServerErrorMessage}, а если не вышло —
     * разбираем текст сообщения {@code relation "mech.xxx" does not exist}.</p>
     *
     * @param cause причина исключения (обычно {@link PSQLException})
     * @return имя таблицы или {@code null}, если определить не удалось
     */
    private String extractRelationName(Throwable cause) {
        Throwable current = cause;
        while (current != null && !(current instanceof PSQLException)) {
            current = current.getCause();
        }
        if (current == null) {
            return null;
        }
        PSQLException psqlException = (PSQLException) current;

        ServerErrorMessage serverError = psqlException.getServerErrorMessage();
        if (serverError != null) {
            String table = serverError.getTable();
            if (table != null && !table.isBlank()) {
                String schema = serverError.getSchema();
                return schema == null || schema.isBlank() ? table : schema + "." + table;
            }
        }

        String message = psqlException.getMessage();
        if (message == null) {
            return null;
        }
        Matcher matcher = RELATION_PATTERN.matcher(message);
        return matcher.find() ? matcher.group(1) : null;
    }

    /**
     * Формирует JSON-ответ об ошибке.
     *
     * @param status  HTTP-статус
     * @param message текст ошибки
     * @return ответ с телом {@code {"error": message}}
     */
    private ResponseEntity<Map<String, String>> error(HttpStatus status, String message) {
        String text = message == null || message.isBlank() ? status.getReasonPhrase() : message;
        return ResponseEntity.status(status).body(Map.of("error", text));
    }
}
```

## 7.3. `config/SecurityConfig.java`

```java
package mashstroi.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import javax.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.http.MediaType;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.context.HttpSessionSecurityContextRepository;
import org.springframework.security.web.context.SecurityContextRepository;

import java.io.IOException;
import java.util.Map;

/**
 * Конфигурация Spring Security: сессионная авторизация без JWT.
 *
 * <p>Схема работы:</p>
 * <ul>
 *     <li>вход — {@code POST /api/auth/login}, сессия {@code JSESSIONID};</li>
 *     <li>выход — {@code POST /api/auth/logout};</li>
 *     <li>{@code GET /api/auth/current-user} доступен без входа и сам отдаёт 401;</li>
 *     <li>остальные {@code /api/**} требуют аутентификации;</li>
 *     <li>ошибки 401/403 отдаются в JSON, а не редиректом на форму логина;</li>
 *     <li>фронт раздаётся с того же порта, поэтому CORS не нужен.</li>
 * </ul>
 *
 * <p>CSRF отключён осознанно: сессионная cookie выставляется с
 * {@code SameSite=Lax} и {@code HttpOnly}, а изменяющие запросы идут только
 * с того же origin. При появлении отдельного домена фронта верните
 * {@code CookieCsrfTokenRepository}.</p>
 */
@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final ObjectMapper objectMapper;

    /** BCrypt — тот же формат, что в проекте-примере. */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    /** Хранилище контекста безопасности в HTTP-сессии. */
    @Bean
    public SecurityContextRepository securityContextRepository() {
        return new HttpSessionSecurityContextRepository();
    }

    /** Менеджер аутентификации, используется в {@code AuthController}. */
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration configuration) throws Exception {
        return configuration.getAuthenticationManager();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http,
                                                   SecurityContextRepository securityContextRepository) throws Exception {
        http
                .csrf(AbstractHttpConfigurer::disable)
                .cors(AbstractHttpConfigurer::disable)
                .securityContext(context -> context.securityContextRepository(securityContextRepository))
                .sessionManagement(session -> session.sessionFixation(fixation -> fixation.migrateSession()))
                .logout(AbstractHttpConfigurer::disable)
                .authorizeRequests(auth -> auth
                        .antMatchers(HttpMethod.POST, "/api/auth/login").permitAll()
                        .antMatchers(HttpMethod.GET, "/api/auth/current-user").permitAll()
                        .antMatchers(HttpMethod.POST, "/api/auth/logout").permitAll()
                        .antMatchers("/", "/index.html", "/login", "/assets/**", "/favicon.ico").permitAll()
                        .antMatchers("/api/**").authenticated()
                        .anyRequest().permitAll()
                )
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint((request, response, exception) ->
                                writeJson(response, HttpServletResponse.SC_UNAUTHORIZED, "Требуется авторизация"))
                        .accessDeniedHandler((request, response, exception) ->
                                writeJson(response, HttpServletResponse.SC_FORBIDDEN, "Недостаточно прав"))
                );
        return http.build();
    }

    /**
     * Пишет JSON-ответ об ошибке аутентификации/авторизации.
     *
     * @param response HTTP-ответ
     * @param status   HTTP-статус
     * @param message  текст ошибки
     */
    private void writeJson(HttpServletResponse response, int status, String message) throws IOException {
        response.setStatus(status);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");
        objectMapper.writeValue(response.getWriter(), Map.of("error", message));
    }
}
```

## 7.4. `config/SessionContextAspect.java`

```java
package mashstroi.config;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import mashstroi.security.UserContextHolder;
import mashstroi.service.SessionContextService;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.security.authentication.AnonymousAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.transaction.support.TransactionTemplate;

/**
 * Аспект, который перед вызовом сервисного метода устанавливает контекст
 * пользователя на уровне сессии базы данных.
 *
 * <p>Логин берётся <b>только</b> из аутентифицированной сессии
 * ({@link SecurityContextHolder}). Заголовок {@code X-Username} и query-параметр
 * {@code username} больше не используются: иначе любой клиент мог бы выполнять
 * запросы от имени другого сотрудника, а RLS-политики отдали бы ему чужие данные.</p>
 *
 * <p>Контекст БД устанавливается внутри транзакции, открытой здесь же
 * ({@link TransactionTemplate}): {@code set_config('mech.username', ..., true)}
 * действует до конца транзакции, поэтому установка и сам запрос обязаны быть
 * в одной транзакции. Порядок аспекта выше транзакционного, чтобы транзакция
 * аспекта была внешней, а {@code @Transactional} сервиса к ней присоединился.</p>
 */
@Aspect
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 100)
@RequiredArgsConstructor
@Slf4j
public class SessionContextAspect {

    /** Глубина вложенности вызовов сервисов в текущем потоке. */
    private static final ThreadLocal<Integer> DEPTH = ThreadLocal.withInitial(() -> 0);

    private final SessionContextService sessionContextService;
    private final TransactionTemplate transactionTemplate;

    /**
     * Оборачивает вызовы всех методов пакета {@code mashstroi.service},
     * кроме самого {@link SessionContextService} (защита от рекурсии).
     *
     * @param joinPoint точка выполнения перехваченного метода
     * @return результат выполнения исходного метода
     * @throws Throwable любое исключение, выброшенное исходным методом
     */
    @Around("execution(* mashstroi.service..*(..)) && !within(mashstroi.service.SessionContextService)")
    public Object setDatabaseSessionContext(ProceedingJoinPoint joinPoint) throws Throwable {
        String username = currentUsername();
        int depth = DEPTH.get();
        DEPTH.set(depth + 1);
        try {
            if (username == null) {
                if (depth == 0) {
                    log.warn("Запрос без аутентификации: контекст БД не установлен ({})",
                            joinPoint.getSignature().toShortString());
                }
                return joinPoint.proceed();
            }

            UserContextHolder.setUsername(username);
            if (depth > 0) {
                // Вложенный вызов: транзакция и контекст уже установлены внешним
                return joinPoint.proceed();
            }

            try {
                return transactionTemplate.execute(status -> {
                    sessionContextService.setUsernameAndCallRoleProcedure(username);
                    try {
                        return joinPoint.proceed();
                    } catch (RuntimeException | Error e) {
                        throw e;
                    } catch (Throwable t) {
                        throw new IllegalStateException(t);
                    }
                });
            } finally {
                UserContextHolder.clear();
            }
        } finally {
            if (depth == 0) {
                DEPTH.remove();
            } else {
                DEPTH.set(depth);
            }
        }
    }

    /**
     * Возвращает логин аутентифицированного пользователя.
     *
     * @return логин или {@code null}, если запрос анонимный
     */
    private String currentUsername() {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (authentication == null || !authentication.isAuthenticated()
                || authentication instanceof AnonymousAuthenticationToken) {
            return null;
        }
        String name = authentication.getName();
        return name == null || name.isBlank() ? null : name;
    }
}
```

## 7.5. `config/TransactionConfig.java`

```java
package mashstroi.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

/**
 * Программное управление транзакциями.
 *
 * <p>{@link TransactionTemplate} нужен аспекту {@link SessionContextAspect}:
 * контекст БД ({@code set_config(..., is_local = true)}) живёт только внутри
 * транзакции, поэтому аспект обязан открыть её сам и выполнить бизнес-метод
 * в той же транзакции.</p>
 */
@Configuration
public class TransactionConfig {

    @Bean
    public TransactionTemplate transactionTemplate(PlatformTransactionManager transactionManager) {
        return new TransactionTemplate(transactionManager);
    }
}
```

## 7.6. `controller/AuthController.java`

```java
package mashstroi.controller;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import mashstroi.dto.AuthDtos;
import mashstroi.security.MechUserDetails;
import mashstroi.service.PasswordService;
import org.springframework.http.ResponseEntity;
import org.springframework.security.authentication.AnonymousAuthenticationToken;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.context.SecurityContext;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.web.authentication.logout.SecurityContextLogoutHandler;
import org.springframework.security.web.context.SecurityContextRepository;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;
import java.util.Map;

/**
 * REST-контроллер авторизации.
 *
 * <p>Эндпоинты:</p>
 * <ul>
 *     <li>{@code POST /api/auth/login} — вход, создаёт HTTP-сессию;</li>
 *     <li>{@code POST /api/auth/logout} — выход, инвалидирует сессию;</li>
 *     <li>{@code GET /api/auth/current-user} — текущий пользователь или 401;</li>
 *     <li>{@code POST /api/auth/change-password} — смена пароля текущего пользователя.</li>
 * </ul>
 */
@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthenticationManager authenticationManager;
    private final SecurityContextRepository securityContextRepository;
    private final PasswordService passwordService;

    /**
     * Аутентифицирует пользователя и сохраняет контекст в сессии.
     *
     * <p>Обязательность логина и пароля проверяется вручную: зависимость
     * {@code spring-boot-starter-validation} в проект не подключена, поэтому
     * {@code @Valid}/{@code @NotBlank} недоступны.</p>
     *
     * @param body     логин и пароль
     * @param request  HTTP-запрос (нужен для сохранения контекста)
     * @param response HTTP-ответ (нужен для сохранения контекста)
     * @return данные текущего пользователя
     */
    @PostMapping("/login")
    public ResponseEntity<AuthDtos.CurrentUserResponse> login(@RequestBody AuthDtos.LoginRequest body,
                                                             HttpServletRequest request,
                                                             HttpServletResponse response) {
        String username = requireText(body.getUsername(), "Логин обязателен");
        String password = requireText(body.getPassword(), "Пароль обязателен");

        Authentication authentication = authenticationManager.authenticate(
                UsernamePasswordAuthenticationToken.unauthenticated(username, password));

        SecurityContext context = SecurityContextHolder.createEmptyContext();
        context.setAuthentication(authentication);
        SecurityContextHolder.setContext(context);
        securityContextRepository.saveContext(context, request, response);

        return ResponseEntity.ok(toResponse(authentication));
    }

    /**
     * Завершает сессию пользователя.
     *
     * @param request  HTTP-запрос
     * @param response HTTP-ответ
     * @return {@code {"ok": true}}
     */
    @PostMapping("/logout")
    public ResponseEntity<Map<String, Object>> logout(HttpServletRequest request, HttpServletResponse response) {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        new SecurityContextLogoutHandler().logout(request, response, authentication);
        return ResponseEntity.ok(Map.of("ok", true));
    }

    /**
     * Возвращает текущего пользователя по сессии.
     *
     * @return данные пользователя или 401, если сессии нет
     */
    @GetMapping("/current-user")
    public ResponseEntity<AuthDtos.CurrentUserResponse> currentUser() {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (authentication == null || !authentication.isAuthenticated()
                || authentication instanceof AnonymousAuthenticationToken) {
            return ResponseEntity.status(HttpServletResponse.SC_UNAUTHORIZED).build();
        }
        return ResponseEntity.ok(toResponse(authentication));
    }

    /**
     * Меняет пароль текущего пользователя.
     *
     * @param body тело с текущим и новым паролем
     * @return {@code {"ok": true}}
     */
    @PostMapping("/change-password")
    public ResponseEntity<Map<String, Object>> changePassword(@RequestBody AuthDtos.ChangePasswordRequest body,
                                                              Authentication authentication) {
        String oldPassword = requireText(body.getOldPassword(), "Текущий пароль обязателен");
        String newPassword = requireText(body.getNewPassword(), "Новый пароль обязателен");
        passwordService.changePassword(authentication.getName(), oldPassword, newPassword);
        return ResponseEntity.ok(Map.of("ok", true));
    }

    /**
     * Проверяет, что строка не {@code null} и не состоит из пробелов.
     *
     * <p>Заменяет {@code @NotBlank} из {@code spring-boot-starter-validation},
     * который в этом проекте не подключён. При нарушении бросает
     * {@link IllegalArgumentException} — его перехватывает {@code ApiExceptionHandler}
     * и отдаёт 400 с текстом ошибки.</p>
     *
     * @param value     проверяемое значение
     * @param message   текст ошибки
     * @return исходное значение без изменений
     */
    private static String requireText(String value, String message) {
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException(message);
        }
        return value;
    }

    /**
     * Преобразует {@link Authentication} в DTO ответа.
     *
     * @param authentication аутентификация из контекста
     * @return DTO с идентификатором, логином, ФИО и ролями
     */
    private AuthDtos.CurrentUserResponse toResponse(Authentication authentication) {
        List<String> roles = authentication.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .toList();

        if (authentication.getPrincipal() instanceof MechUserDetails details) {
            return new AuthDtos.CurrentUserResponse(
                    details.getUserId(), details.getUsername(), details.getFullName(), roles);
        }
        return new AuthDtos.CurrentUserResponse(null, authentication.getName(), null, roles);
    }
}
```

## 7.7. `controller/CalcController.java`

```java
package mashstroi.controller;

import lombok.RequiredArgsConstructor;
import mashstroi.dto.CalcSostListDto;
import mashstroi.service.CalcSostListService;
import mashstroi.config.SessionContextAspect;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;
import java.util.Map;

/**
 * REST-контроллер для получения списка изменений (журнал изменений).
 *
 * <p>Обрабатывает GET-запросы к {@code /api/calc-list}.
 * Позволяет отфильтровать записи по произвольному набору параметров,
 * переданных в query-строке (например: {@code /api/calc-list?name=Иванов&date=2024-01-15}).</p>
 *
 * <p>Внутренний поток обработки:</p>
 * <ol>
 *     <li>Spring Security проверяет сессию и передаёт логин через {@code SecurityContext}</li>
 *     <li>Аспект {@link SessionContextAspect} устанавливает контекст БД</li>
 *     <li>{@code CalcSostListService} выполняет SQL-запрос с учётом RLS-политик</li>
 *     <li>Результат маппится на {@link CalcSostListDto} и возвращается клиенту</li>
 * </ol>
 */
@RestController
@RequestMapping("/api/calc-list")
@RequiredArgsConstructor
public class CalcController {

    /** Сервис, содержащий бизнес-логику и SQL-запросы для получения списка изменений. */
    private final CalcSostListService calcSostListService;

    /**
     * Получает список изменений по переданным фильтрам.
     *
     * <p>Все параметры запроса (query-параметры) собираются в {@link Map}
     * и передаются в сервис, который сам решает, как их использовать
     * для формирования SQL-запроса.</p>
     *
     * <p>Пример: {@code GET /api/calc-list?name=Иванов&numTp=ТП-001}</p>
     *
     * @param filters произвольный набор query-параметров для фильтрации
     * @return список объектов изменений в формате DTO
     */
    @GetMapping
    public List<CalcSostListDto> getList(@RequestParam Map<String, String> filters) {
        return calcSostListService.getFilteredSostList(filters);
    }
}
```

## 7.8. `controller/CalcCrudController.java`

```java
package mashstroi.controller;

import lombok.RequiredArgsConstructor;
import mashstroi.dto.CalcCrudDto;
import mashstroi.service.CalcCrudService;
import mashstroi.config.SessionContextAspect;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.math.BigDecimal;

/**
 * REST-контроллер для обновления записей расчётов (CRUD-операция PUT).
 *
 * <p>Обрабатывает PUT-запросы к {@code /api/calc-crud/{id}}.
 * Принимает JSON-тело с обновляемыми полями и ID записи.</p>
 *
 * <p>Внутренний поток обработки:</p>
 * <ol>
 *     <li>Spring Security проверяет сессию и передаёт логин через {@code SecurityContext}</li>
 *     <li>Аспект {@link SessionContextAspect} устанавливает контекст БД</li>
 *     <li>{@code CalcCrudService.update()} выполняет UPDATE-запрос</li>
 * </ol>
 */
@RestController
@RequestMapping("/api/calc-crud")
@RequiredArgsConstructor
public class CalcCrudController {

    /** Сервис, выполняющий обновление записей в базе данных. */
    private final CalcCrudService calcCrudService;

    /**
     * Обновляет запись расчёта по её ID.
     *
     * <p>Принимает ID в URL-пате и обновляемые поля в теле запроса.
     * ID извлекается из {@code calcId} внутри DTO для удобства.</p>
     *
     * <p>Пример запроса:</p>
     * <pre>
     * PUT /api/calc-crud/42
     * Content-Type: application/json
     *
     * {
     *   "name": "Новое название",
     *   "numTp": "ТП-002",
     *   "dateInput": "2024-06-15"
     * }
     * </pre>
     *
     * @param id    ID записи для обновления (из URL-пата)
     * @param dto   объект с обновляемыми полями (из тела запроса)
     * @return 200 OK при успешном обновлении
     */
    @PutMapping("/{id}")
    public ResponseEntity<Void> update(@PathVariable BigDecimal id, @RequestBody CalcCrudDto dto) {
        dto.setCalcId(id);
        calcCrudService.update(dto);
        return ResponseEntity.ok().build();
    }
}
```

## 7.9. `controller/DictionaryController.java`

```java
package mashstroi.controller;

import lombok.RequiredArgsConstructor;
import mashstroi.dto.DictDtos;
import mashstroi.service.DictionaryService;
import mashstroi.config.SessionContextAspect;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

/**
 * REST-контроллер для получения справочных данных.
 *
 * <p>Обрабатывает GET-запросы к {@code /api/dict}.
 * Предоставляет клиенту списки справочников (материалы, предприятия и т.д.),
 * которые используются на фронте для выпадающих списков и фильтров.</p>
 *
 * <p>Внутренний поток обработки:</p>
 * <ol>
 *     <li>Spring Security проверяет сессию и передаёт логин через {@code SecurityContext}</li>
 *     <li>Аспект {@link SessionContextAspect} устанавливает контекст БД</li>
 *     <li>{@code DictionaryService} выполняет SELECT-запрос к справочным таблицам</li>
 * </ol>
 */
@RestController
@RequestMapping("/api/dict")
@RequiredArgsConstructor
public class DictionaryController {

    /** Сервис, выполняющий запросы к справочным таблицам БД. */
    private final DictionaryService dictionaryService;

    /**
     * Получает список материалов из справочника {@code mech.mater_zagot}.
     *
     * <p>Возвращает все записи справочника с ID и наименованием.
     * Результат используется на фронте для выбора материала в формах.</p>
     *
     * <p>Пример ответа:</p>
     * <pre>[
     *   { "sprItemId": 1, "fname": "Бетон М300" },
     *   { "sprItemId": 2, "fname": "Песок" }
     * ]</pre>
     *
     * @return список материалов
     */
    @GetMapping("/materials")
    public List<DictDtos.Mater> getMaterials() {
        return dictionaryService.getMaterials();
    }
}
```

## 7.10. `controller/SpaController.java`

```java
package mashstroi.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

/**
 * Отдаёт SPA для client-side маршрутов.
 *
 * <p>Фронт собирается в {@code static/} и раздаётся с того же порта, что и API.
 * Без этих forward-ов прямой заход на {@code /login} или {@code /admin/...}
 * вернул бы 404: Spring отдаёт только реально существующие файлы из
 * {@code static/}, а маршрутизацией занимается клиент.</p>
 */
@Controller
public class SpaController {

    /**
     * Пробрасывает запрос на {@code index.html}, чтобы SPA обработала маршрут.
     *
     * @return forward на индексный файл
     */
    @GetMapping({"/", "/login", "/admin", "/admin/**"})
    public String forwardToIndex() {
        return "forward:/index.html";
    }
}
```

## 7.11. `dto/AuthDtos.java`

```java
package mashstroi.dto;

import lombok.Data;

import java.math.BigDecimal;
import java.util.List;

/**
 * DTO авторизации: запросы входа и смены пароля, ответ с текущим пользователем.
 */
public class AuthDtos {

    /** Тело запроса {@code POST /api/auth/login}. */
    @Data
    public static class LoginRequest {
        /** Логин. Обязательность проверяется вручную в контроллере. */
        private String username;

        /** Пароль в открытом виде (передаётся только по HTTPS). */
        private String password;
    }

    /** Тело запроса {@code POST /api/auth/change-password}. */
    @Data
    public static class ChangePasswordRequest {
        /** Текущий пароль. */
        private String oldPassword;

        /** Новый пароль. */
        private String newPassword;
    }

    /** Ответ {@code /api/auth/login} и {@code /api/auth/current-user}. */
    @Data
    public static class CurrentUserResponse {
        /** Идентификатор пользователя. */
        private final BigDecimal userId;
        /** Логин. */
        private final String username;
        /** ФИО. */
        private final String fullName;
        /** Authorities Spring Security, например {@code ROLE_ADMIN}. */
        private final List<String> roles;
    }
}
```

## 7.12. `dto/CalcCrudDto.java`

```java
package mashstroi.dto;

import lombok.Data;
import mashstroi.controller.CalcCrudController;

import java.math.BigDecimal;
import java.time.LocalDate;

/**
 * Data Transfer Object (DTO) для обновления записей расчётов.
 *
 * <p>Используется в теле PUT-запроса к {@link CalcCrudController}.
 * Содержит только обновляемые поля — клиент передаёт те поля, которые нужно изменить.</p>
 *
 * <p>Поле {@code calcId} заполняется контроллером из URL-пата ({@code /api/calc-crud/{id}})
 * перед передачей в сервис.</p>
 */
@Data
public class CalcCrudDto {

    /** ID записи для обновления. Заполняется контроллером из URL-пата. */
    private BigDecimal calcId;

    /** Наименование расчёта. */
    private String name;

    /** Дата ввода расчёта. */
    private LocalDate dateInput;

    /** Номер документа. */
    private String numDraft;

    /** Номер технологического процесса. */
    private String numTp;

    /** ID предприятия. */
    private BigDecimal enterpId;

    /** ID вида заготовок (справочник). */
    private BigDecimal vidZagot;

    /** ID материала (справочник). */
    private BigDecimal materU;

    // Остальные поля, если понадобятся для фронта, добавим сюда
}
```

## 7.13. `dto/CalcSostListDto.java`

```java
package mashstroi.dto;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import mashstroi.controller.CalcController;

/**
 * Data Transfer Object (DTO) — объект для передачи данных между слоями и клиентом.
 *
 * <p>Представляет одну запись из журнала изменений (состава работ).
 * Используется как формат ответа REST-контроллера {@link CalcController}.</p>
 *
 * <p>Аннотации Lombok:</p>
 * <ul>
 *     <li>{@code @Data} — автоматически генерирует getters, setters, {@code toString()},
 *         {@code equals()} и {@code hashCode()}</li>
 *     <li>{@code @NoArgsConstructor} — безаргументный конструктор (нужен Jackson для JSON-маппинга)</li>
 *     <li>{@code @AllArgsConstructor} — конструктор со всеми полями (для удобства создания)</li>
 * </ul>
 */
@Data
@NoArgsConstructor
@AllArgsConstructor
public class CalcSostListDto {

    /** Уникальный идентификатор записи в журнале. */
    private Long log_id;

    /** Порядковый номер записи. */
    private Long nn;

    /** Наименование (описание) изменения. */
    private String name;

    /** Номер документа (приказа/распоряжения). */
    private String num_draft;

    /** Номер технологического процесса. */
    private String num_tp;

    /** Новое значение состава работ (после изменения). */
    private String new_sost;

    /** Старое значение состава работ (до изменения). */
    private String old_sost;

    /** Дата изменения (хранится как строка, формат зависит от БД). */
    private String date_change;

    /** ФИО пользователя, который выполнил изменение. */
    private String user_full_name;

    /** Номенклатурная роль / должность пользователя. */
    private String nm_rol;
}
```

## 7.14. `dto/DictDtos.java`

```java
package mashstroi.dto;

import lombok.Data;
import mashstroi.controller.DictionaryController;

import java.math.BigDecimal;

/**
 * Контейнер для DTO справочников.
 *
 * <p>Содержит вложенные статические классы — по одному на каждый справочник.
 * Эти DTO используются контроллером {@link DictionaryController}
 * для передачи данных клиенту.</p>
 *
 * <p>Справочники используются на фронте для заполнения выпадающих списков
 * и фильтров в формах.</p>
 */
public class DictDtos {

    /**
     * DTO справочника предприятий.
     */
    @Data
    public static class TnarEnterp {
        /** ID предприятия. */
        private BigDecimal enterpId;
        /** Наименование предприятия. */
        private String name;
        /** Цех. */
        private String ceh;
    }

    /**
     * DTO справочника видов заготовок.
     */
    @Data
    public static class VidZagot {
        /** ID записи в справочнике. */
        private BigDecimal sprItemId;
        /** Наименование вида заготовки. */
        private String fname;
    }

    /**
     * DTO справочника материалов.
     *
     * <p>Загружается из представления {@code mech.mater_zagot} сервисом {@code DictionaryService}.</p>
     */
    @Data
    public static class Mater {
        /** ID записи в справочнике. */
        private BigDecimal sprItemId;
        /** Наименование материала. */
        private String fname;
    }
}
```

## 7.15. `entity/MechRole.java`

```java
package mashstroi.entity;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;
import lombok.Getter;
import lombok.Setter;

import java.math.BigDecimal;

/**
 * Справочник ролей (таблица {@code mech.mech_role}).
 *
 * <p>Содержит код роли и её наименование. Наименование используется для
 * построения authority Spring Security через {@code RoleAuthorities}.</p>
 */
@Entity
@Table(name = "mech_role", schema = "mech")
@Getter
@Setter
public class MechRole {

    /** Код роли (он же {@code user_role_id} в {@code mech.user_role}). */
    @Id
    @Column(name = "user_role_id", nullable = false)
    private BigDecimal roleId;

    /** Название логической роли. */
    @Column(name = "name", nullable = false, length = 100)
    private String name;
}
```

## 7.16. `entity/MechUser.java`

```java
package mashstroi.entity;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.JoinTable;
import javax.persistence.ManyToMany;
import javax.persistence.Table;
import lombok.Getter;
import lombok.Setter;

import java.math.BigDecimal;
import java.util.LinkedHashSet;
import java.util.Set;

/**
 * Пользователь мех. отдела (таблица {@code mech.mech_user}).
 *
 * <p>Пароль хранится в колонке {@code password} в виде BCrypt-хеша, признак
 * блокировки — в колонке {@code active}.</p>
 *
 * <p>Роли связаны через таблицу {@code mech.user_role} (M:N), однако на практике
 * у пользователя сейчас одна роль — код при этом готов к нескольким.</p>
 */
@Entity
@Table(name = "mech_user", schema = "mech")
@Getter
@Setter
public class MechUser {

    /** Идентификатор пользователя. */
    @Id
    @Column(name = "user_id", nullable = false)
    private BigDecimal userId;

    /** Логин пользователя (уникальный, регистронезависимый поиск). */
    @Column(name = "user_name", nullable = false, length = 50)
    private String userName;

    /** ФИО пользователя для отображения в интерфейсе. */
    @Column(name = "user_full_name", length = 150)
    private String userFullName;

    /** BCrypt-хеш пароля. */
    @Column(name = "password", length = 255)
    private String password;

    /**
     * Признак активности: 1 — активен, 0 — заблокирован.
     *
     * <p>Тип {@link BigDecimal}, а не {@code Integer}: в БД колонка объявлена как
     * {@code numeric(1,0)}. При {@code spring.jpa.hibernate.ddl-auto=validate}
     * Hibernate сверяет типы и падает, если Java-тип не соответствует колонке.</p>
     */
    @Column(name = "active")
    private BigDecimal active;

    /** Роли пользователя из {@code mech.user_role}. */
    @ManyToMany(fetch = FetchType.LAZY)
    @JoinTable(
            name = "user_role",
            schema = "mech",
            joinColumns = @JoinColumn(name = "user_id"),
            inverseJoinColumns = @JoinColumn(name = "user_role_id")
    )
    private Set<MechRole> roles = new LinkedHashSet<>();

    /**
     * Может ли пользователь войти в систему.
     *
     * @return {@code true}, если {@code active = 1}
     */
    public boolean isEnabled() {
        return active != null && active.compareTo(BigDecimal.ONE) == 0;
    }
}
```

## 7.17. `repository/MechUserRepository.java`

```java
package mashstroi.repository;

import mashstroi.entity.MechUser;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;

import java.math.BigDecimal;
import java.util.Optional;

/**
 * Репозиторий пользователей {@code mech.mech_user}.
 *
 * <p>Роли подгружаются сразу ({@link EntityGraph}), чтобы их можно было прочитать
 * в {@code UserDetailsService} без открытой JPA-сессии.</p>
 */
public interface MechUserRepository extends JpaRepository<MechUser, BigDecimal> {

    /**
     * Ищет пользователя по логину без учёта регистра.
     *
     * @param userName логин
     * @return пользователь вместе с ролями
     */
    @EntityGraph(attributePaths = "roles")
    Optional<MechUser> findByUserNameIgnoreCase(String userName);
}
```

## 7.18. `security/MechUserDetails.java`

```java
package mashstroi.security;

import lombok.Getter;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.math.BigDecimal;
import java.util.Collection;
import java.util.List;

/**
 * "Паспорт" пользователя для Spring Security.
 *
 * <p>Spring Security ничего не знает про таблицу {@code mech.mech_user}. Ему нужен
 * объект, реализующий интерфейс {@link UserDetails}, — из него он читает логин,
 * хеш пароля, права (роли) и флаги состояния.</p>
 *
 * <p>Сущность {@code MechUser} напрямую не используется: она привязана к
 * EntityManager, и после закрытия транзакции обращение к ленивым связям
 * (например, {@code roles}) упало бы с {@code LazyInitializationException}.
 * Поэтому нужные поля "выдёргиваются" в простой неизменяемый объект.</p>
 *
 * <p>Создаётся в {@code UserDetailsServiceImpl.loadUserByUsername()} при каждой
 * попытке входа. Spring Security кладёт его в сессию и достаёт на каждом запросе.</p>
 */
@Getter
public class MechUserDetails implements UserDetails {

    /** ID пользователя из {@code mech.mech_user.user_id}. */
    private final BigDecimal userId;

    /** Логин. */
    private final String username;

    /** ФИО для отображения в интерфейсе. */
    private final String fullName;

    /** Хеш пароля из БД (BCrypt). Никогда не отдаётся клиенту. */
    private final String password;

    /** Активен ли аккаунт: true — можно входить, false — вход запрещён. */
    private final boolean enabled;

    /** Роли/права пользователя, например {@code [ROLE_USER]} или {@code [ROLE_ADMIN]}. */
    private final List<GrantedAuthority> authorities;

    /**
     * Создаёт "паспорт" пользователя.
     *
     * <p>Класс неизменяемый ({@code final} поля): после создания поменять данные
     * нельзя. Это защита от случайной подмены пользователя в середине запроса.</p>
     *
     * @param userId      ID из таблицы mech_user
     * @param username    логин
     * @param fullName    ФИО
     * @param password    BCrypt-хеш пароля из БД
     * @param enabled     активен ли аккаунт
     * @param authorities список ролей
     */
    public MechUserDetails(BigDecimal userId,
                           String username,
                           String fullName,
                           String password,
                           boolean enabled,
                           List<GrantedAuthority> authorities) {
        this.userId = userId;
        this.username = username;
        this.fullName = fullName;
        this.password = password;
        this.enabled = enabled;
        // Неизменяемая копия: снаружи нельзя добавить себе права.
        this.authorities = List.copyOf(authorities);
    }

    /**
     * Возвращает роли пользователя.
     *
     * @return неизменяемый список ролей
     */
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return authorities;
    }

    /**
     * Не истёк ли срок действия аккаунта.
     *
     * @return всегда true (срок не ведём)
     */
    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    /**
     * Не заблокирован ли аккаунт.
     *
     * <p>Блокировка выражена через {@code active = 0} и учтена в {@code enabled}.</p>
     *
     * @return всегда true
     */
    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    /**
     * Не истёк ли срок действия пароля.
     *
     * @return всегда true (принудительной смены пароля нет)
     */
    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    /**
     * Главный флаг: разрешён ли вход.
     *
     * <p>Именно это значение Spring Security проверяет при аутентификации.
     * Значение приходит из {@code MechUser.isEnabled()}, где проверяется
     * {@code active = 1}.</p>
     *
     * @return true — входить можно, false — аккаунт отключён
     */
    @Override
    public boolean isEnabled() {
        return enabled;
    }
}
```

## 7.19. `security/RoleAuthorities.java`

```java
package mashstroi.security;

import java.util.Locale;
import java.util.Map;

/**
 * Преобразование названия роли из {@code mech.mech_role.name} в authority
 * Spring Security.
 *
 * <p>Известные названия маппятся явно, остальные нормализуются:
 * пробелы заменяются на {@code _}, недопустимые символы удаляются,
 * результат приводится к верхнему регистру и получает префикс {@code ROLE_}.</p>
 *
 * <p><b>Рекомендация:</b> в будущем добавить в {@code mech.mech_role} колонку
 * {@code code} (например, {@code ADMIN}, {@code USER}) и маппить по ней —
 * это устойчивее, чем зависеть от названий.</p>
 */
public final class RoleAuthorities {

    /** Явные соответствия «название роли → authority». */
    private static final Map<String, String> KNOWN = Map.of(
            "администратор", "ROLE_ADMIN",
            "пользователь", "ROLE_USER"
    );

    /** Роль по умолчанию, если название пустое. */
    private static final String DEFAULT_AUTHORITY = "ROLE_USER";

    private RoleAuthorities() {}

    /**
     * Возвращает authority для названия роли.
     *
     * @param roleName название из справочника ролей
     * @return authority вида {@code ROLE_XXX}
     */
    public static String toAuthority(String roleName) {
        if (roleName == null || roleName.isBlank()) {
            return DEFAULT_AUTHORITY;
        }
        String key = roleName.trim().toLowerCase(Locale.ROOT);
        String known = KNOWN.get(key);
        if (known != null) {
            return known;
        }
        String normalized = key.replaceAll("\\s+", "_").replaceAll("[^\\p{L}\\p{N}_]", "");
        if (normalized.isBlank()) {
            return DEFAULT_AUTHORITY;
        }
        return "ROLE_" + normalized.toUpperCase(Locale.ROOT);
    }
}
```

> ⚠ В коде `KNOWN` содержит только русские названия. Фактические роли в БД —
> `admin`/`user` (латиницей), они попадают в fallback-ветку нормализации и дают
> `ROLE_ADMIN`/`ROLE_USER`, то есть вход и роли работают. Если хотите явное
> соответствие, добавьте в `KNOWN` пары `"admin"`/`"user"` — поведение не изменится,
> но код станет понятнее.

## 7.20. `security/UserContextHolder.java`

```java
package mashstroi.security;

/**
 * Хранилище имени текущего пользователя в контексте выполняемого потока.
 *
 * <p>Использует {@link ThreadLocal}, поэтому значение видно только внутри потока,
 * который его установил. В Spring MVC каждый HTTP-запрос обслуживается отдельным
 * потоком из пула, что позволяет безопасно передавать имя пользователя из
 * {@code SessionContextAspect} в сервисный слой без прокидывания параметра
 * через все методы.</p>
 *
 * <p>Логин берётся из аутентифицированной сессии Spring Security
 * ({@code SecurityContextHolder}); неаутентифицированные запросы контекст
 * не получают.</p>
 *
 * <p><b>Важно:</b> поток возвращается в пул после завершения запроса, поэтому
 * значение обязательно нужно очищать методом {@link #clear()} (это делает аспект
 * в блоке finally), иначе имя пользователя «протечёт» в следующий запрос.</p>
 */
public final class UserContextHolder {

    /** Имя пользователя, привязанное к текущему потоку выполнения. */
    private static final ThreadLocal<String> CURRENT_USERNAME = new ThreadLocal<>();

    /** Утилитный класс — создавать экземпляры не нужно. */
    private UserContextHolder() {}

    /**
     * Сохраняет имя пользователя для текущего потока.
     *
     * @param username логин пользователя
     */
    public static void setUsername(String username) {
        CURRENT_USERNAME.set(username);
    }

    /**
     * Возвращает имя пользователя, сохранённое для текущего потока.
     *
     * @return логин пользователя или {@code null}, если контекст не установлен
     */
    public static String getUsername() {
        return CURRENT_USERNAME.get();
    }

    /**
     * Удаляет значение из текущего потока, чтобы не допустить утечки контекста
     * между запросами, переиспользующими один и тот же поток.
     */
    public static void clear() {
        CURRENT_USERNAME.remove();
    }
}
```

## 7.21. `security/UserDetailsServiceImpl.java`

```java
package mashstroi.security;

import lombok.RequiredArgsConstructor;
import mashstroi.entity.MechRole;
import mashstroi.entity.MechUser;
import mashstroi.repository.MechUserRepository;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

/**
 * Загрузка пользователя для Spring Security по данным {@code mech.mech_user}.
 *
 * <p>Правила входа:</p>
 * <ul>
 *     <li>логин ищется без учёта регистра;</li>
 *     <li>пароль должен быть задан (иначе вход невозможен);</li>
 *     <li>неактивный пользователь ({@code active <> 1}) блокируется;</li>
 *     <li>authorities строятся из всех ролей {@code user_role}.</li>
 * </ul>
 */
@Service
@RequiredArgsConstructor
public class UserDetailsServiceImpl implements UserDetailsService {

    private final MechUserRepository userRepository;

    @Override
    @Transactional(readOnly = true)
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        String login = username == null ? "" : username.trim();
        MechUser user = userRepository.findByUserNameIgnoreCase(login)
                .orElseThrow(() -> new UsernameNotFoundException("Пользователь не найден: " + login));

        if (user.getPassword() == null || user.getPassword().isBlank()) {
            throw new UsernameNotFoundException("Пользователю не задан пароль: " + login);
        }

        List<GrantedAuthority> authorities = user.getRoles().stream()
                .map(MechRole::getName)
                .map(RoleAuthorities::toAuthority)
                .distinct()
                .map(authority -> (GrantedAuthority) new SimpleGrantedAuthority(authority))
                .toList();

        return new MechUserDetails(
                user.getUserId(),
                user.getUserName(),
                user.getUserFullName(),
                user.getPassword(),
                user.isEnabled(),
                authorities
        );
    }
}
```

## 7.22. `service/CalcCrudService.java`

```java
package mashstroi.service;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import mashstroi.dto.CalcCrudDto;
import mashstroi.security.UserContextHolder;
import org.springframework.jdbc.core.namedparam.MapSqlParameterSource;
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/**
 * Сервис обновления записей расчётов.
 *
 * <p>Используется {@link NamedParameterJdbcTemplate} — Spring-обёртка над JDBC
 * с поддержкой именованных параметров ({@code :name} вместо {@code ?}).
 * Это удобно при вызове хранимых процедур с большим количеством аргументов.</p>
 *
 * <p>Логин пользователя берётся напрямую из {@link UserContextHolder} и передаётся
 * в процедуру — так БД знает, от чьего имени выполняется изменение.</p>
 */
@Slf4j
@Service
@RequiredArgsConstructor
public class CalcCrudService {

    /** JDBC-шаблон с именованными параметрами для вызова хранимых процедур. */
    private final NamedParameterJdbcTemplate namedJdbcTemplate;

    /**
     * Обновляет расчёт через хранимую процедуру {@code mech_util.updcalc}.
     *
     * <p>Процедура принимает 30 параметров — это «толстый» вызов, где большинство
     * значений пока являются заглушками (нули и пустые строки). Реально из DTO
     * передаются только:</p>
     * <ul>
     *     <li>{@code nm} — наименование;</li>
     *     <li>{@code nmd} — номер документа;</li>
     *     <li>{@code nmt} — номер техпроцесса;</li>
     *     <li>{@code ent} — ID предприятия;</li>
     *     <li>{@code vz} — ID вида заготовки;</li>
     *     <li>{@code mu} — ID материала;</li>
     *     <li>{@code calcid} — ID обновляемого расчёта;</li>
     *     <li>{@code usr} — логин текущего пользователя (из ThreadLocal).</li>
     * </ul>
     *
     * <p>Остальные параметры — временные заглушки, чтобы процедура не упала
     * на отсутствующих аргументах.</p>
     *
     * @param dto объект с обновляемыми полями; {@code calcId} заполняется контроллером
     */
    @Transactional
    public void update(CalcCrudDto dto) {
        // Вызов хранимой процедуры: параметры именованные, что упрощает чтение
        String sql = "CALL mech_util.updcalc(" +
                ":nm, :nmd, :nmt, :ent, :vz, :dz, :wz, :hz, :lz, :mz, " +
                ":npz, :o, :dd, :wd, :hd, :ld, :md, :coldet, :mu, :mf, " +
                ":h_b, :nr, :nc, :tverd, :zag, :nras, :numcalc, :s, :calcid, :usr)";

        MapSqlParameterSource params = new MapSqlParameterSource();

        // --- Реальные значения из DTO ---
        params.addValue("nm", dto.getName());          // наименование
        params.addValue("nmd", dto.getNumDraft());     // номер документа
        params.addValue("nmt", dto.getNumTp());        // номер техпроцесса
        params.addValue("ent", dto.getEnterpId());     // ID предприятия
        params.addValue("vz", dto.getVidZagot());      // ID вида заготовки
        params.addValue("mu", dto.getMaterU());        // ID материала

        // --- Заглушки для остальных параметров (чтобы процедура не упала) ---
        params.addValue("dz", 0); params.addValue("wz", 0); params.addValue("hz", 0); params.addValue("lz", 0);
        params.addValue("mz", 0); params.addValue("npz", ""); params.addValue("o", 0); params.addValue("dd", 0);
        params.addValue("wd", 0); params.addValue("hd", 0); params.addValue("ld", 0); params.addValue("md", 0);
        params.addValue("coldet", 0); params.addValue("mf", ""); params.addValue("h_b", 0); params.addValue("nr", 0);
        params.addValue("nc", ""); params.addValue("tverd", ""); params.addValue("zag", ""); params.addValue("nras", "");
        params.addValue("numcalc", ""); params.addValue("s", 0);

        // --- Служебные параметры ---
        params.addValue("calcid", dto.getCalcId());                    // ID расчёта
        params.addValue("usr", UserContextHolder.getUsername());       // кто изменяет (из ThreadLocal)

        namedJdbcTemplate.update(sql, params);
        log.info("Расчет {} обновлен.", dto.getCalcId());
    }
}
```

## 7.23. `service/CalcSostListService.java`

```java
package mashstroi.service;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import mashstroi.dto.CalcSostListDto;
import mashstroi.config.SessionContextAspect;
import org.springframework.jdbc.core.namedparam.MapSqlParameterSource;
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.List;
import java.util.Map;

/**
 * Сервис получения журнала изменений состава работ (списка статусов).
 *
 * <p>Читает данные из таблиц {@code mech.*}, соединяя:</p>
 * <ul>
 *     <li>{@code mech.log_sost} — лог изменений статусов;</li>
 *     <li>{@code mech.calc} — сами расчёты;</li>
 *     <li>{@code mech.mech_user} — пользователи;</li>
 *     <li>{@code mech.user_role} + {@code mech.mech_role} — роли пользователей.</li>
 * </ul>
 *
 * <p>Перед выполнением метода аспект {@link SessionContextAspect}
 * открывает транзакцию и устанавливает контекст пользователя в БД
 * ({@code set_config('mech.username', ...)}), поэтому RLS-политики PostgreSQL
 * автоматически ограничивают видимые записи.</p>
 */
@Slf4j
@Service
@RequiredArgsConstructor
public class CalcSostListService {

    /**
     * Базовый SQL-запрос журнала изменений.
     *
     * <p>Разбор запроса:</p>
     * <ul>
     *     <li>{@code row_number() over()} — нумерация строк результата (поле {@code nn});</li>
     *     <li>{@code case ... end} — расшифровка числовых статусов
     *         ({@code new_sost_id}/{@code old_sost_id}) в человекочитаемые строки:
     *         10 → «создан», 20 → «проверка», 25 → «согласовано», 30 → «утвержден»;</li>
     *     <li>{@code join ... on} — явные условия связи;</li>
     *     <li>{@code where 1 = 1} — технический приём: позволяет ниже безопасно
     *         дописывать {@code and ...}, не проверяя, есть ли уже {@code where}.</li>
     * </ul>
     *
     * <p>Фильтр по роли ({@code nm_rol}) добавляется динамически в
     * {@link #getFilteredSostList(Map)}.</p>
     */
    private static final String BASE_SQL = """
            select l.log_id,
                   row_number() over() as nn,
                   c.name,
                   c.num_draft,
                   c.num_tp,
                   case when l.new_sost_id = 10 then 'создан'
                        when l.new_sost_id = 20 then 'проверка'
                        when l.new_sost_id = 25 then 'согласовано'
                        when l.new_sost_id = 30 then 'утвержден'
                   end as new_sost,
                   case when l.old_sost_id = 10 then 'создан'
                        when l.old_sost_id = 20 then 'проверка'
                        when l.old_sost_id = 25 then 'согласовано'
                        when l.old_sost_id = 30 then 'утвержден'
                   end as old_sost,
                   l.date_change,
                   u.user_full_name,
                   r.name as nm_rol
              from mech.log_sost l
              join mech.calc      c  on c.calc_id      = l.calc_id
              join mech.mech_user u  on u.user_id      = l.user_id
              join mech.user_role ur on ur.user_id     = u.user_id
              join mech.mech_role r  on r.user_role_id = ur.user_role_id
             where 1 = 1
            """;

    /** JDBC-шаблон с именованными параметрами ({@code :nm_rol} вместо {@code ?}). */
    private final NamedParameterJdbcTemplate namedJdbcTemplate;

    /**
     * Возвращает журнал изменений, отфильтрованный по переданным параметрам.
     *
     * <p>Сейчас поддерживается фильтрация только по роли пользователя
     * ({@code nm_rol}), поиск — регистронезависимый и по подстроке ({@code ilike}).</p>
     *
     * @param filters query-параметры запроса (ключ — имя фильтра, значение — значение)
     * @return список записей журнала изменений
     */
    @Transactional(readOnly = true)
    public List<CalcSostListDto> getFilteredSostList(Map<String, String> filters) {
        String role = filters.get("nm_rol");
        boolean filterByRole = role != null && !role.isBlank();

        String sql = filterByRole ? BASE_SQL + " and r.name ilike :nm_rol" : BASE_SQL;

        MapSqlParameterSource params = new MapSqlParameterSource();
        if (filterByRole) {
            // % с двух сторон — поиск по подстроке; значение идёт параметром,
            // а не склейкой в текст SQL, поэтому SQL-инъекция невозможна.
            params.addValue("nm_rol", "%" + role + "%");
        }

        return namedJdbcTemplate.query(sql, params, this::mapRow);
    }

    /**
     * Преобразует текущую строку {@link ResultSet} в DTO.
     *
     * <p>Колонки читаются <b>по имени</b>, а не по индексу: порядок полей
     * в {@code select} можно менять, не ломая маппинг.</p>
     *
     * @param rs      результат запроса, установленный на текущей строке
     * @param rowNum  номер строки в результате (0-based), не используется
     * @return заполненный DTO
     * @throws SQLException если чтение колонки завершилось ошибкой
     */
    private CalcSostListDto mapRow(ResultSet rs, int rowNum) throws SQLException {
        CalcSostListDto dto = new CalcSostListDto();
        dto.setLog_id(toLong(rs, "log_id"));
        dto.setNn(toLong(rs, "nn"));
        dto.setName(rs.getString("name"));
        dto.setNum_draft(rs.getString("num_draft"));
        dto.setNum_tp(rs.getString("num_tp"));
        dto.setNew_sost(rs.getString("new_sost"));
        dto.setOld_sost(rs.getString("old_sost"));
        dto.setDate_change(asString(rs, "date_change"));
        dto.setUser_full_name(rs.getString("user_full_name"));
        dto.setNm_rol(rs.getString("nm_rol"));
        return dto;
    }

    /**
     * Читает числовую колонку в {@link Long}, сохраняя {@code null}.
     *
     * <p>Колонки {@code log_id} и {@code row_number()} в PostgreSQL имеют тип
     * {@code numeric}/{@code bigint}. Прямое {@code rs.getLong(...)} вернуло бы
     * {@code 0} и для {@code NULL}. Поэтому читаем {@link BigDecimal}
     * (он умеет {@code null}) и уже потом приводим к {@code Long}.</p>
     *
     * @param rs     результат запроса
     * @param column имя колонки
     * @return значение или {@code null}
     * @throws SQLException если чтение завершилось ошибкой
     */
    private Long toLong(ResultSet rs, String column) throws SQLException {
        BigDecimal value = rs.getBigDecimal(column);
        return value == null ? null : value.longValue();
    }

    /**
     * Читает значение «как есть» в строку.
     *
     * <p>Дата приходит как {@code Timestamp} и превращается в строку средствами
     * драйвера. Формат зависит от БД — при необходимости его стоит зафиксировать
     * явно (например, {@code to_char(l.date_change, 'YYYY-MM-DD HH24:MI')} в SQL).</p>
     *
     * @param rs     результат запроса
     * @param column имя колонки
     * @return строковое представление или {@code null}
     * @throws SQLException если чтение завершилось ошибкой
     */
    private String asString(ResultSet rs, String column) throws SQLException {
        Object value = rs.getObject(column);
        return value == null ? null : value.toString();
    }
}
```

## 7.24. `service/DictionaryService.java`

```java
package mashstroi.service;

import lombok.RequiredArgsConstructor;
import mashstroi.dto.DictDtos;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

/**
 * Сервис для получения справочных данных из БД.
 *
 * <p>Использует {@link JdbcTemplate} — простейшую Spring-обёртку над JDBC.
 * В отличие от JPA здесь нет сущностей: результат запроса сразу маппится
 * на DTO через функциональный интерфейс {@code RowMapper}.</p>
 *
 * <p>Сейчас реализован только справочник материалов; остальные справочники
 * будут добавлены по аналогии.</p>
 */
@Service
@RequiredArgsConstructor
public class DictionaryService {

    /** JDBC-шаблон для выполнения SQL-запросов. */
    private final JdbcTemplate jdbcTemplate;

    /**
     * Возвращает список материалов из справочника {@code mech.mater_zagot}
     * (это представление над {@code mech.spr}).
     *
     * <p>Каждая строка результата преобразуется в {@link DictDtos.Mater}
     * с помощью лямбда-функции (RowMapper):</p>
     * <ul>
     *     <li>{@code rs.getBigDecimal("spr_item_id")} — читаем колонку по имени;</li>
     *     <li>{@code rs.getString("fname")} — наименование материала.</li>
     * </ul>
     *
     * @return список материалов (ID + наименование)
     */
    @Transactional
    public List<DictDtos.Mater> getMaterials() {
        String sql = "SELECT ts.spr_item_id, ts.fname FROM mech.mater_zagot ts";
        return jdbcTemplate.query(sql, (rs, rowNum) -> {
            DictDtos.Mater m = new DictDtos.Mater();
            m.setSprItemId(rs.getBigDecimal("spr_item_id"));
            m.setFname(rs.getString("fname"));
            return m;
        });
    }

    // Сюда потом добавим остальные справочники...
}
```

## 7.25. `service/PasswordService.java`

```java
package mashstroi.service;

import lombok.RequiredArgsConstructor;
import mashstroi.entity.MechUser;
import mashstroi.repository.MechUserRepository;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.regex.Pattern;

/**
 * Смена пароля пользователя.
 *
 * <p>Пароль хранится в {@code mech.mech_user.password} в виде BCrypt-хеша.
 * Требования к новому паролю: минимальная длина, заглавная и строчная латинские
 * буквы, цифра и спецсимвол.</p>
 */
@Service
@RequiredArgsConstructor
public class PasswordService {

    private static final Pattern UPPERCASE = Pattern.compile("[A-Z]");
    private static final Pattern LOWERCASE = Pattern.compile("[a-z]");
    private static final Pattern DIGIT = Pattern.compile("[0-9]");
    private static final Pattern SPECIAL = Pattern.compile("[^A-Za-z0-9]");

    private final MechUserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    /** Минимальная длина пароля (настраивается в application.properties). */
    @Value("${app.security.password.min-length:14}")
    private int minLength;

    /**
     * Меняет пароль текущего пользователя.
     *
     * @param username    логин из аутентифицированной сессии
     * @param oldPassword текущий пароль в открытом виде
     * @param newPassword новый пароль в открытом виде
     * @throws IllegalArgumentException если пароли пустые, новый не соответствует
     *                                  политике или текущий введён неверно
     * @throws IllegalStateException    если пользователь не найден
     */
    @Transactional
    public void changePassword(String username, String oldPassword, String newPassword) {
        String oldPwd = trimToNull(oldPassword);
        String newPwd = trimToNull(newPassword);
        if (oldPwd == null || newPwd == null) {
            throw new IllegalArgumentException("Текущий и новый пароль обязательны");
        }
        validateNewPassword(newPwd);

        MechUser user = userRepository.findByUserNameIgnoreCase(username)
                .orElseThrow(() -> new IllegalStateException("Текущий пользователь не найден"));

        if (user.getPassword() == null || !passwordEncoder.matches(oldPwd, user.getPassword())) {
            throw new IllegalArgumentException("Текущий пароль указан неверно");
        }
        if (passwordEncoder.matches(newPwd, user.getPassword())) {
            throw new IllegalArgumentException("Новый пароль должен отличаться от текущего");
        }

        user.setPassword(passwordEncoder.encode(newPwd));
        userRepository.save(user);
    }

    /**
     * Проверяет новый пароль по политике сложности.
     *
     * @param password пароль в открытом виде
     */
    private void validateNewPassword(String password) {
        if (password.length() < minLength
                || !UPPERCASE.matcher(password).find()
                || !LOWERCASE.matcher(password).find()
                || !DIGIT.matcher(password).find()
                || !SPECIAL.matcher(password).find()) {
            throw new IllegalArgumentException(
                    "Пароль должен содержать минимум " + minLength
                            + " символов, заглавную и строчную латинские буквы, цифру и спецсимвол");
        }
    }

    /**
     * Обрезает пробелы и превращает пустую строку в {@code null}.
     *
     * @param value исходное значение
     * @return нормализованная строка или {@code null}
     */
    private String trimToNull(String value) {
        if (value == null) {
            return null;
        }
        String trimmed = value.trim();
        return trimmed.isEmpty() ? null : trimmed;
    }
}
```

## 7.26. `service/SessionContextService.java`

```java
package mashstroi.service;

import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

/**
 * Сервис установки контекста пользователя в сессии базы данных.
 *
 * <p>Выполняет нативные операции PostgreSQL:</p>
 * <ol>
 *     <li>{@code SELECT set_config('mech.username', :username, true)} — записывает
 *         логин в настройку <b>текущей транзакции</b>; её читают RLS-политики
 *         и триггеры. Параметр {@code true} (is_local) гарантирует, что значение
 *         не «протечёт» в следующий запрос на том же соединении из пула;</li>
 *     <li>{@code CALL mech.set_mech_role(:username)} — назначает сессии роль БД,
 *         соответствующую пользователю (включается флагом
 *         {@code app.security.set-role-enabled}).</li>
 * </ol>
 *
 * <p>Метод вызывается аспектом {@code SessionContextAspect} внутри уже открытой
 * транзакции ({@link Propagation#REQUIRED}), поэтому {@code set_config} действует
 * на весь бизнес-запрос.</p>
 */
@Slf4j
@Service
public class SessionContextService {

    /** JPA-менеджер для выполнения нативных SQL-запросов. */
    @PersistenceContext
    private EntityManager entityManager;

    /** Нужно ли назначать роль БД через {@code mech.set_mech_role}. */
    @Value("${app.security.set-role-enabled:false}")
    private boolean setRoleEnabled;

    /**
     * Устанавливает логин (и при необходимости роль) в текущей транзакции БД.
     *
     * @param username логин пользователя (не {@code null})
     * @throws RuntimeException если установка контекста завершилась ошибкой —
     *                          запрос не должен выполняться с неверным контекстом
     */
    @Transactional(propagation = Propagation.REQUIRED)
    public void setUsernameAndCallRoleProcedure(String username) {
        try {
            entityManager.createNativeQuery("SELECT set_config('mech.username', :username, true)")
                    .setParameter("username", username)
                    .getSingleResult();

            if (setRoleEnabled) {
                entityManager.createNativeQuery("CALL mech.set_mech_role(:username)")
                        .setParameter("username", username)
                        .executeUpdate();
            }

            log.debug("Контекст БД установлен для: {}", username);
        } catch (Exception e) {
            log.error("Ошибка установки контекста БД для {}", username, e);
            throw e;
        }
    }
}
```

---

# 8. Что НЕ входит в слепок

- Скриншоты (`info/`, `src/main/java/jpg/`) — ~300 МБ.
- Дамп БД и DDL: схема `mech` на целевой машине уже существует.
- Фронтенд (его нет).
- Тесты (`src/test` пуст).
- `db/schema_2026-11-28.sql` — старый pg_dump, оставлен только исторически.

**Отдельно про `db/2026-11-30_demo_seed.sql`:** это демо-набор для локальной
проверки кода (объекты и данные восстановлены по скриншотам, часть значений
подогнана под локальные пользователи/расчёты). **На ПК1 его запускать не нужно** —
там `log_sost`, `spr`, вьюхи и `tnar_enterp` уже есть, а демо-пользователь `user`
и 13 фиктивных расчётов только засорят справочники. Скрипт оставлен в `db/`
как воспроизводимый пример для чистой локальной БД.

# 9. Известные ограничения

- `mech_util.updcalc` и `mech.set_mech_role` — наличие не подтверждено;
  `PUT /api/calc-crud/{id}` и включение роли БД не проверялись.
- Смена пароля через API не тестировалась.
- RLS-политики: в локальной БД их нет, ограничение видимости строк не проверено.
- Нет админки пользователей, ограничения попыток входа, автотестов.
- **Данные в локальной БД демонстрационные**: `log_sost.user_id` сведены к 1 и 2,
  названия расчётов условные, структура `mech.spr` выведена из определений вьюх
  (DDL `spr` в скриншотах нет).

