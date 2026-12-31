
# HTB — Bobby's Bistro (Medium)

> **Platform:** Hack The Box  
> **Challenge:** Bobby's Bistro  
> **Difficulty:** Medium  
> **Category:** Web  
> **Solved:** 30 December 2026  
> **Instance used during this write-up:** `154.57.164.77:44348`

## Summary

Bobby's Bistro is a Flask application with a chat feature, user profiles, and administrator announcements. The challenge can be solved by chaining several weaknesses:

1. SQL injection in the profile lookup exposes the administrator's user ID.
2. An unrestricted upload filename allows path traversal and arbitrary file writing.
3. The upload path can overwrite the application's public JWKS file.
4. The application trusts that JWKS when validating RS256 JWTs, allowing a forged administrator token signed with an attacker-controlled RSA key.
5. The administrator announcement endpoint passes user-controlled Markdown output into Chameleon's `PageTemplate`, resulting in server-side Python expression evaluation.
6. The template expression reads `/flag.txt`.

**Flag:**

```text
HTB{0c2f5f137XXXXXXXXXXXXXXXXXXXXXXX}
```

---

## 1. Reconnaissance

The supplied archive contained a Flask application. The most relevant files were:

- `app.py` — application routes and business logic.
- `auth.py` — JWT key generation and validation.
- `models.py` — SQLAlchemy models.
- `bot.py` — administrator bot behaviour.
- `templates/admin/index.pt` — administrator announcement form.
- `Dockerfile` — container build configuration.

The target was serving plain HTTP on the supplied port. HTTPS returned a TLS version error, so the target base URL was set to:

```bash
export BASE="http://154.57.164.77:44348"
```

The source showed that `/profile` used an unsafe SQL expression:

```python
user_data = (
    db.session.query(User).filter(text("token='{}'".format(token))).all()
)
```


```

The chat upload code also joined the supplied filename directly to the upload directory:

```python
attachments=UPLOADS_DIR + "/" + file.filename

if file.filename:
    file.save(UPLOADS_DIR + "/" + file.filename)
```

No filename normalization or path containment check was visible.

Finally, the administrator announcement route rendered Markdown output as a Chameleon page template:

```python
content = markdown.markdown(request.form.get("announcement"))

if content:
    for i in '$#{}"_.':
        content = content.replace(i, "")

tpl = PageTemplate(content)
res = tpl.render()
```

This was a potential server-side template injection point.

## 2. Register and log in

Create a normal account and save the authentication cookie:

```bash
USER="munna_$(date +%s)"
PASS="BistroTest_2026"

printf '[+] Username: %s\n' "$USER"

curl -sS -i -c /tmp/bobby.cookies -b /tmp/bobby.cookies \
  "$BASE/register" \
  --data-urlencode "username=$USER" \
  --data-urlencode "password=$PASS"

curl -sS -i -c /tmp/bobby.cookies -b /tmp/bobby.cookies \
  "$BASE/login" \
  --data-urlencode "username=$USER" \
  --data-urlencode "password=$PASS"
```

The login response set an `auth_token` cookie and redirected to `/chat`.
