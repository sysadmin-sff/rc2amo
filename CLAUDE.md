# rc2amocrm — правила работы

Репозиторий ПУБЛИЧНЫЙ.
- Никогда не создавать и не коммитить appsettings.json / appsettings.*.json.
- Никаких токенов, JWT, client secret, паролей в коде, комментариях, тестах, логах.
  Для примеров конфигурации — только appsettings.example.json с пустыми значениями.
- Перед каждым коммитом: grep -rnE "eyJ[A-Za-z0-9_-]{30,}|def50[0-9a-f]{30,}" .

Прод:
- Сервис крутится на сервере под pm2 (dotnet RingCentral_amoCRM.dll, порт 5038,
  ASPNETCORE_PATHBASE=/rc2amocrm). Деплой делается вручную, не отсюда.
- Живой appsettings.json на сервере перезаписывается самим приложением
  (обновление токенов). Любая логика, меняющая формат этого файла, — только
  с явного согласия.
- Изменения — в отдельной ветке. Сборка `dotnet build -c Release` должна
  проходить без ошибок.

Контекст:
- Уже исправлено: парсинг startTime как UTC, TotalMinutes вместо Minutes,
  дедупликация по call ID в памяти (HashSet, сбрасывается при рестарте).

  Проверено на проде (amoCRM v4, screenfactory):
- call_in/call_out: params.uniq принимается; created_at при создании
  принимается и сохраняется как есть; updated_at = момент создания.
- call_in/call_out: params.source ОБЯЗАТЕЛЕН и не может быть пустым —
  400 params.source NotBlank/NotNullable. RC CallLog не гарантирует
  record.from.name/record.to.name (пусто для внешних абонентов без
  записи в адресной книге) — всегда нужен fallback (используется
  "RingCentral").
- call_in/call_out: params.duration ТОЖЕ ОБЯЗАТЕЛЕН — 400 FieldMissing
  без него. Как и params.source, ни в одном официальном источнике не
  заявлен обязательным — обязательность обоих полей выяснена только
  по факту 400 в проде. Для источников без естественной длительности
  разговора (голосовая почта) — передавать 0, лишь бы поле
  присутствовало в params.
  Подтверждённый минимальный рабочий набор params для call_in/call_out:
  uniq, duration, source, phone, call_responsible (link — опционален,
  можно не передавать, если пустой).
- sms_in/sms_out: params.uniq НЕ принимается (400 FieldNotExpected).
- call_in/call_out и, судя по всему, другие note_type: params.call_responsible
  ограничен 255 символами — 400 TooLong на этом поле, если превысить (прод,
  28 октября, длинная расшифровка голосового). Без ограничения заметка не
  создаётся вовсе. См. AmoCrmService.TruncateForAmoCrm — усекается с "…" на
  конце, применяется к call_responsible (оба типа заметок, звонки и
  голосовые) и, запасом, к source.
- amoCRM Drive (drive-b.amocrm.ru, создание upload-сессии и загрузка частей
  файла) может вернуть 401 ErrOAuth2Exception, когда основной Bearer-токен
  ещё валиден для /api/v4/* (контакты/заметки отвечают 200 всё это время) —
  проверено на проде, 30 октября ~12:28-13:41, ~10 записей звонков потеряно
  за это время. Рестарт сервиса (форсит обновление токена при старте) сразу
  чинит загрузку — то есть сама проблема в токене, просто раньше ничего не
  реагировало на такой 401 обновлением. См. AmoCrmService.
  ForceRefreshAccessTokenAsync/PostToDriveWithAuthRetryAsync — один
  принудительный refresh и один повтор запроса на 401, для создания сессии
  и для каждой части загрузки отдельно.
- Голосовая почта (RingCentral message-store): регистр слова "voicemail"
  РАЗНЫЙ в разных частях API RC — не опечатка, проверено прямыми запросами:
  - eventFilter подписки (создание/обновление подписки на вебхуки):
    только `type=Voicemail` (строчная m). `type=VoiceMail` и
    `messageType=VoiceMail` дают 400 CMN-101 "Parameter [eventFilters]
    value is invalid".
  - Чтение message-store (ListMessagesParameters при выборке сообщений):
    `messageType=VoiceMail` (заглавная M).
  - Значение changes[].type в самом теле вебхука отдельно не проверялось —
    сравнение с ним в коде сделано регистронезависимым на всякий случай.

Собственные номера компании:
- Номер компании заведён в amoCRM как контакт(ы) ("Screen Factory FL",
  "SCREEN FACTORY") — без фильтра заметки уходили в их сделки (прод,
  закрытая сделка 25044259, 9 заметок за окт–ноя). CompanyNumbers:Excluded
  (env CompanyNumbers__Excluded, через запятую, сравнение по последним
  10 цифрам, по умолчанию пусто) — в FindLeadByPhoneNumberAsync: искомый
  номер из списка → сразу null (no_lead); контакты, у которых в PHONE есть
  номер из списка, выбрасываются из кандидатов; не осталось — null.
  Действует на все пути (POLL/STARTUP/LATE, голосовые, SMS).
- Это СТРАХОВКА, а не штатный фильтр: все пути передают номер второй
  стороны (звонки — AmoCrmService.SelectCallCounterpartyNumber, по
  direction: Inbound→from, Outbound→to; SMS — входящие from, исходящие to;
  голосовые — from). Номер компании в поиске = warning с path=... (VM/SMS/
  POLL/STARTUP/LATE + id и from/to), т.е. сигнал недоработки, а не норма.
- Голосовые: прод, VM id=3597596724037 — RC отдал from=+12395445464 (номер
  компании) для голосового клиента на основной номер; код уже брал from, не
  to. Номера клиента в таком сообщении нет — пишется warning
  reason=from_is_company_number со всеми from/to, причина (переадресация/
  IVR?) пока не выяснена.

Call log:
- withRecording=true в call log — решение ПЕРЕСМОТРЕНО (раньше было
  намеренным фильтром, отсекавшим все пропущенные звонки целиком). Теперь
  управляется флагом MissedCalls:Enabled (env MissedCalls__Enabled,
  по умолчанию false):
  - false (как раньше) — withRecording=true во всех трёх путях (POLL,
    STARTUP, LateAttach), пропущенные звонки не обрабатываются вовсе.
  - true — withRecording убирается из запроса к RC во всех трёх путях,
    а какие именно result обрабатывать — решает отдельный allowlist
    MissedCalls:ProcessResults (env MissedCalls__ProcessResults, список
    через запятую, по умолчанию "Call connected,Accepted,Missed,Hang Up").
    Записи с result не из этого списка молча пропускаются
    (action=skip reason=result_not_in_allowlist в логе).
  - result="Voicemail" НЕ входит в список по умолчанию и не должен туда
    добавляться: голосовая почта уже обрабатывается отдельно через
    message-store (см. voicemail-фичу, регистр "Voicemail"/"VoiceMail"
    выше). Если Voicemail попадёт в allowlist, один пропущенный звонок
    с голосовым сообщением даст ДВЕ заметки — одну от call log (call_in),
    одну от voicemail-пути (тоже call_in, но с отдельным uniq = id
    голосового сообщения RC, не id звонка).
  - Пропущенные звонки (result=Missed/Hang Up) идут в ту же заметку
    call_in/call_out, что и обычные, с params.duration ПРИНУДИТЕЛЬНО 0
    (игнорируя record.duration) и пометкой "(пропущенный звонок)" и в
    source, и в call_responsible (см. MissedCallResults/isMissed в
    AmoCrmService.CreateCallNoteAsync). record.duration для этих result —
    время гудков до обрыва/автоответчика, а не длительность разговора
    (разговора не было); если отправить его как есть, amoCRM рисует
    заметку как обычный звонок с длительностью и кнопкой "Прослушать",
    которая ведёт в никуда (записи нет) — проверено на проде
    (uniq=ALX5Rg-kGFurxM1A, result=Missed, duration=37). Отдельного поля под
    статус звонка в params call_in/call_out нет — amoCRM v4 документирует
    только uniq/duration/source/link/phone/call_responsible, выбор отразить
    статус текстом сделан из-за отсутствия альтернативы в задокументированной
    схеме.
  - Пометка ТОЛЬКО в source не видна менеджеру: amoCRM выводит
    params.call_responsible в заголовок записи в ленте сделки (как у
    голосовых — см. CreateVoicemailNoteAsync), а source — нет. Прод,
    сделка 23546553: голосовое показывает пометку в заголовке ("Входящий
    звонок ... кому: Голосовое сообщение [...]"), пропущенный — нет
    ("Входящий звонок ... кому: +1... -"). Поэтому пометка "ПРОПУЩЕННЫЙ
    ЗВОНОК — " добавляется и в call_responsible тоже (перед
    "{phone} - {name}" callee, без потери этой информации).
  - record.recording == null для пропущенных — ожидаемо, не ошибка;
    ProcessSingleCallAsync и так пропускает скачивание записи, когда
    record.recording?.id == null.
  - Рост объёма (прод, 3 дня: 87 обрабатывалось → +38 при снятии
    фильтра) не требует правок RcHeavyGroupRateLimiter/пагинации:
    лимитер гейтит только call-log-list и recording-content; у
    пропущенных звонков записи нет, то есть нагрузка на recording-content
    не растёт, а page cap (10 страниц × 100/POLL, 50 × 100/STARTUP и
    LateAttach) имеет большой запас на дополнительные ~13 записей/день.
  - Неудачная загрузка записи в POLL (RecordingUploadOutcome.Failed,
    failClosed=false — у LATE/STARTUP, failClosed=true, другое поведение:
    звонок откладывается целиком, см. ProcessSingleCallAsync) заметка всё
    равно создаётся без записи — ТАК ЖЕ, как раньше, звонок больше не
    всплывёт сам: NoteExistsAsync увидит эту заметку на следующих циклах и
    даст action=dup, а LateAttachService ищет кандидатов по изменившимся
    contact/lead (updated_at), а не "звонки без заметки" — для звонка на
    уже существующий, ничем не тронутый после звонка лид это условие
    никогда не выполнится (подтверждено: ничего в кодовой базе не
    предполагает и не проверяло, что сам звонок трогает updated_at лида в
    amoCRM). Полный ретрай-докачки записи с PATCH существующей заметки —
    отдельная задача, не сделана. Сейчас только пометка "(запись не
    загружена)" в source и "ЗАПИСЬ НЕ ЗАГРУЖЕНА — " в call_responsible
    (параметр recordingUploadFailed в CreateCallNoteAsync), чтобы менеджер
    видел разницу с звонком, у которого записи не было изначально.