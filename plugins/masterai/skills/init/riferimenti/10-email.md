# Email (fase 9)

## Template

- Componenti Blade: `<x-mail.layout :mail="$message ?? null" title="…" preheader="…">`, `<x-mail.button :url="…">`
  (una sola azione per email) e `<x-mail.note>` per avvisi secondari.
- Nelle email Tailwind non funziona: **stili in linea e tabelle**. È l'unico posto in cui si scrivono i colori in
  esadecimale, presi dalla palette ed elencati in cima a `components/mail/layout.blade.php`.
- Logo in **PNG** (`public/brand/<slug>-email.png`: molti client di posta non mostrano gli SVG), incorporato nel
  messaggio, non caricato da internet.
- Ogni email ha la versione solo testo (`text:` nel `Content` del Mailable).
- Testi nella lingua del progetto, tono cordiale e diretto; nessun dato personale oltre al nome del destinatario.

## Mailable

- `PasswordLinkMail` (base) con `ResetPasswordMail` (recupero) e `UserInvitationMail` (invito): oggetto, testo e
  scadenza presi da `PasswordLink`.
- Invio sincrono per ora (nessuna coda); la coda è un passo della produzione.

## Sviluppo

- Tutte le email vanno a **Mailpit** (servizio del Codespace e di Docker, interfaccia sulla porta 8025). I `.env`
  creati da `post-create.sh` puntano già lì.
- **Mai il mailer `log`**: scriverebbe link e indirizzi nei file di log.
- Produzione: server SMTP e mittente da definire con l'utente (capitolo futuro).

## Test

Per ogni Mailable: destinatario, oggetto, link con il solo token, scadenza nel testo, versione solo testo, nessun
dato personale oltre al nome.
