# 🧪 Review шаблону системи: контрольованість і перевіряльність

**Вихідні файли (з шаблону):** `main.py`, `Dockerfile`, `deployment.yaml`, `ci.yml`, `terraform/main.tf`, `terraform/variables.tf`, `README.md`, `lab.md`

Нижче — мінімум **5** архітектурних порушень із фокусом на тому, **які сигнали відсутні**, який **принцип/патерн** порушено, і що саме виправити так, щоб систему можна було **перевіряти гейтами** (CI/policy-as-code) і **контролювати** (runtime).

---

## 🔴 Проблема №1: Немає контракту API та типізації (нема “сигналу” що є коректним)

**Файл:** `main.py`

**Фрагмент (як у шаблоні):**
```python
@app.get("/user")
def get_user(id):
    # ❌ no typing, no response_model, no validation
    return {"id": id, "name": "Alice"}
```

**Який сигнал/перевірка відсутні**
- Схемна валідація запитів/відповідей (Pydantic + `response_model`)
- Контракт як артефакт (OpenAPI JSON) для contract-tests
- Типізація параметрів (щоб SAST/лінтери реально ловили проблеми)

**Порушений принцип / патерн**
- **“Невидимість”**: система не підказує, що є “правильним” форматом даних
- **Fail-fast**: помилки даних вилізуть у runtime, а не на гейтах

**Архітектурне виправлення**
- Ввести Pydantic-моделі (`UserOut`, `LoginIn`, …)
- Додати `response_model`, типи параметрів (`id: int`)
- Експортувати OpenAPI (наприклад, `GET /openapi.json`) і робити contract-check у CI

---

## 🔴 Проблема №2: Небезпечний парсинг JSON + “секрет у коді” (обхід контролю)

**Файл:** `main.py`

**Фрагмент (як у шаблоні):**
```python
@app.post("/login")
def login(request: Request):
    data = request.json()  # ❌ no schema, unsafe parsing
    if data["password"] == "secret":
        return {"status": "ok"}
```

**Який сигнал/перевірка відсутні**
- Валідація структури `LoginIn` (щоб `password`/`username` були обовʼязкові й мали правила)
- Заборона hardcoded credentials (Semgrep rule / секрет-скан)
- Аудит auth-подій (успіх/фейл логінів), кореляція запитів

**Порушений принцип / патерн**
- **Secure-by-default**: вхід дозволяє небезпечні сценарії за замовчуванням
- **Separation of concerns**: auth логіка “змішана” з транспортом, нема централізованого контролю

**Архітектурне виправлення**
- `login(payload: LoginIn)` замість `Request.json()`
- Пароль/хеш — **лише з Secret/Vault**, не з коду
- Логувати security events: `auth.login.success|fail`

---

## 🔴 Проблема №3: Неконсистентні порти та health-check (система “сама себе ламає”)

**Файли:** `Dockerfile`, `deployment.yaml`

**Фрагменти (як у шаблоні):**
- `Dockerfile` запускає на `8000`:
```dockerfile
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- `deployment.yaml` очікує `8080` і `/health`:
```yaml
ports:
  - containerPort: 8080
livenessProbe:
  httpGet:
    path: /health
    port: 8080
```

**Який сигнал/перевірка відсутні**
- CI перевірка узгодженості маніфестів (kube-linter/kube-score)
- Наявність endpoint’ів `/health`/`/ready` у додатку як контракту runtime

**Порушений принцип / патерн**
- **Контрольованість**: без стабільного health-протоколу система не є керованою
- **Reproducibility**: різні частини “домовились про різне”

**Архітектурне виправлення**
- Стандартизувати порт (наприклад, `8000`) і health endpoint (`/health`)
- Додати `readinessProbe` + `livenessProbe`
- Додати CI гейт на kube-linter/kube-score

---

## 🔴 Проблема №4: Dockerfile не під supply-chain контролем (нема SBOM/сканів/PoLP)

**Файл:** `Dockerfile`

**Фрагмент (як у шаблоні):**
```dockerfile
FROM python:3.10
RUN pip install fastapi uvicorn
```

**Який сигнал/перевірка відсутні**
- Pin версій залежностей (керованість, відтворюваність)
- Image scanning (Trivy) як гейт
- Запуск від non-root (policy check у CI/OPA)
- SBOM (Syft) / підпис образу (Cosign) — хоча б на рівні навчального шаблону

**Порушений принцип / патерн**
- **Supply-chain security**
- **PoLP** (контейнер зазвичай запускається як root)

**Архітектурне виправлення**
- `python:3.12-slim` + non-root user
- `requirements.txt` з pinned/ranged версіями
- CI: `trivy fs` + `trivy image` + (опційно) SBOM

---

## 🔴 Проблема №5: CI не є безпековим шлюзом (нема гейтів)

**Файл:** `ci.yml`

**Фрагмент (як у шаблоні):**
```yaml
- name: Build container
  run: docker build -t user-api .
```

**Який сигнал/перевірка відсутні**
- Secret scanning (gitleaks)
- SAST (Semgrep)
- Dependency scan (pip-audit / osv-scanner)
- IaC scan (checkov/tfsec)
- Container scan (Trivy)

**Порушений принцип / патерн**
- **Shift-left security**
- **Gatekeeping**: неможливо гарантувати, що “погане” не пройде

**Архітектурне виправлення**
- Додати окремий job `security` з обовʼязковими сканами
- “Fail pipeline” на HIGH/CRITICAL та на знайдених секретах
- Зробити jobs required через branch protection (на GitHub)

---

## 🔴 Проблема №6: Terraform відкриває периметр назовні без guardrails

**Файл:** `terraform/main.tf`

**Фрагмент (як у шаблоні):**
```hcl
cidr_blocks = ["0.0.0.0/0"]  # ❌ відкрита зона
```

**Який сигнал/перевірка відсутні**
- IaC security scan (checkov/tfsec) на PR
- Policy-as-code на `plan` (OPA/Conftest — як бонус)
- Змінні/allowlist (щоб було “безпечне за замовчуванням”)

**Порушений принцип / патерн**
- **PoLP** і **secure defaults**
- Defense-in-depth (нема мережевого барʼєру)

**Архітектурне виправлення**
- `allowed_ingress_cidrs` як variable (allowlist)
- Заборона `0.0.0.0/0` policy-правилом
- CI: checkov/tfsec як required job

---

# ✅ Чеклист архітектурних сигналів

| 🔦 Сигнал                                  | Є / Немає | Коментар |
|--------------------------------------------|-----------|----------|
| OpenAPI / `response_model`                  | ❌        | Нема контракту → нема contract-tests |
| Типізація даних (Pydantic)                  | ❌        | Вхід/вихід не валідовані |
| Secrets через SecretRef / Vault / CSI       | ⚠️        | У `deployment.yaml` є `secretRef`, але в коді є hardcoded “secret” |
| CI перевірки (Trivy, Semgrep, gitleaks)     | ❌        | CI лише збирає контейнер |
| IaC scanning (checkov/tfsec)                | ❌        | Terraform дозволяє 0.0.0.0/0 |
| OPA / policy-as-code                        | ❌        | Нема примусу PoLP/заборон |
| Ізоляція контейнера (non-root, seccomp)     | ❌        | Нема securityContext у deployment |
| Мінімальні привілеї (drop caps, RO filesystem)| ❌      | Нема runtime-guardrails |
| Health/Readiness протокол                   | ❌        | Порти/ендпоінти не узгоджені |
| Аудит дій / структуровані логи              | ❌        | Нема security events / request_id |

---

## 🧾 Підсумок
Шаблон навмисно **не формує перевірюваних сигналів** (контракт, policy, security CI, runtime-ізоляція, IaC guardrails), тому його легко “обійти” і складно контролювати.
У папці `fix/` додано приклад базового виправлення файлів, який створює мінімальний security baseline.
