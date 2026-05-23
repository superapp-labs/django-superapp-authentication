# Project guide for Claude — `django-superapp-authentication`

Copier template for the **`authentication` superapp** — wraps `django-allauth` for the Django admin login + a public-site session/account flow. Bootstrap with:

```bash
django_superapp bootstrap-app --template-repo https://github.com/superapp-labs/django-superapp-authentication ./authentication
```

**Read [`./README.md`](./README.md) and the upstream [`../django-superapp/CONVENTIONS.md`](https://github.com/superapp-labs/django-superapp/blob/main/CONVENTIONS.md) first.** This file is the contributor brief.

## Hard rules when contributing

1. **Native Unfold for any admin surface.** The authentication app's `admin.py` registers a `User` ModelAdmin and SHOULD subclass `SuperAppModelAdmin` (from `admin_portal`). Do not introduce admin templates outside of Unfold's layout system.
2. **One class per file** for any new model, form, or backend. The toolkit-wide rule (see parent `CONVENTIONS.md`) applies: a second model added here means a new file at `models/<class_name>.py`, never appending to `models.py`. Downstream consumers split this app's `models.py` automatically (per their own `CLAUDE.md`); shipping a per-file layout here makes their integration painless.
3. **Email is the username.** `User.USERNAME_FIELD = 'email'`. Don't add a `username` field. The custom manager (`CustomUserManager`) is the entry point for `createsuperuser` and friends — keep its `create_superuser` / `create_user` signatures stable.
4. **`requirements.txt` must use modern PEP 508 syntax.** Old-style egg fragments — `git+https://github.com/.../allauth.git#egg=django-allauth[socialaccount]` — are rejected by pip 25+. The correct form is:
   ```
   django-allauth[socialaccount] @ git+https://github.com/iosifnicolae2/django-allauth.git
   ```
   Tested in `awesome-repositories.com`'s backend with pip 26.1.1. Audit before each release.
5. **Don't shadow Django's `auth.User`.** This app's `User` IS the project's `AUTH_USER_MODEL` for downstream Django code. Apps that wrap a *different* user table (e.g. better-auth in `awesome-repositories.com`) must use a distinct class name (`AppUser`) and not set `AUTH_USER_MODEL`. Document this expectation in `README.md` so consumers don't get confused.
6. **Migrations are stable.** The migrations directory is the canonical schema for `auth_user` extras (anonymous_id, phone_number, etc.). Adding columns is OK; renaming/removing columns is breaking — bump the template version + document the migration path before merging.

## Common edits

- **Add a profile field** → migrate `User` (or a related model), update `forms.py` if it's user-editable, update `admin.py` `list_display` / `fieldsets` if it should appear in admin. Run a downstream consumer to catch fixture/seed drift.
- **Tweak allauth** → `settings.py extend_superapp_settings`. Avoid copying allauth defaults verbatim — extend.
- **Social provider** → it's installed via `django-allauth[socialaccount]` already; configure via env / admin, not by hardcoding here.

## What downstream consumers depend on

- `superapp.apps.authentication.models.User` as `AUTH_USER_MODEL`
- `superapp.apps.authentication.models.CustomUserManager` (for `createsuperuser`)
- `superapp.apps.authentication.forms.LoginForm` (used by `SuperAppAdminSite`)
- The migrations listed in `migrations/` (these define the staff/admin user table downstream Django code expects)

## Companion files for agents

`AGENTS.md` is a symlink to this file so agent tools that look for either filename pick up the same rules.
