---
title: Dictabo — Privacy Policy
---

# Dictabo — Privacy Policy

*Last updated: 17 December 2026*

Dictabo ("the app") is a voice-dictation app for Android published by appsgpg (contact: [appsgpg@gmail.com](mailto:appsgpg@gmail.com)). This policy explains what data the app handles and why. In short: **Dictabo does not collect analytics, has no accounts and does not sell or share your data.** With your own API key, your voice goes only to the transcription service you choose. With the optional **Dictabo Cloud** subscription, it goes through our server to the AI providers we use (section 7).

## 1. Data the app processes

| Data | What happens | Where it goes |
|---|---|---|
| **Voice recordings** | Recorded only while you dictate. Sent to the transcription service you selected (Groq, OpenAI, Mistral, xAI or Google Gemini) and **deleted from the device immediately afterwards**, whether the request succeeds or fails. | Your chosen provider, with your API key. |
| **Transcribed text** | If you enable "AI cleanup", the transcript (and the words in your personal dictionary) is sent to the cleanup provider you selected (Groq, OpenAI, Anthropic or Google Gemini) to remove fillers and fix punctuation. The result is inserted into the text field you are using. | Your chosen provider, with your API key. |
| **API keys** | Stored only on your device, encrypted with the Android Keystore (AES-256-GCM). Sent only to the matching provider to authenticate your requests. | Your device and the matching provider. |
| **Personal dictionary, styles and settings** | Stored only on your device. Dictionary terms are sent as spelling hints together with each dictation. | Your device (and your provider, as hints). |
| **Dictation history** | Optional. Kept only on your device for 24 hours (default), always, or not at all, as you choose. You can delete it at any time. If you use "Export history", the app creates a file and hands it to the Android share menu; it goes only where you choose to send it. | Your device (and wherever you choose to share an export). |
| **Purchase status** | The one-time unlock and the Dictabo Cloud subscription are processed by Google Play. The app only receives the purchase status from Google Play to unlock features. | Google Play (and our server, for Dictabo Cloud; see section 7). |

App data is excluded from Android backups (`allowBackup=false`), so it never leaves the device through backups.

## 2. Accessibility service

Dictabo uses the Android **AccessibilityService API** to show the floating dictation bubble over other apps and to type the dictated text into the field you are using. To do this, it only reads **which text field is focused and its current text**, so it can insert at the cursor position. **It never reads password fields**, and it does not collect, store or share any other screen content. The service is only active if you enable it, and you can turn it off at any time in Android settings.

## 3. Microphone

The microphone is used only while you are dictating (you start and stop each recording). A persistent notification is shown while the bubble is ready to dictate, as required by Android.

## 4. Third-party services

When you use them, the following providers process your data under their own terms and privacy policies, linked to your own account:

- Groq — <https://groq.com/privacy-policy/>
- OpenAI — <https://openai.com/policies/privacy-policy>
- Mistral AI — <https://legal.mistral.ai/terms/privacy-policy>
- xAI — <https://x.ai/legal/privacy-policy>
- Google Gemini API — <https://ai.google.dev/gemini-api/terms> and <https://policies.google.com/privacy>
- Anthropic — <https://www.anthropic.com/legal/privacy>
- Google Play (purchases) — <https://policies.google.com/privacy>

Dictabo does not control how these providers process data; please review their policies (for example, their data-retention settings for API usage). Note that some providers treat free usage differently: for example, Google may use content sent with a free (unpaid) Gemini API key to improve its products, and human reviewers may read it; Google states that this does not apply to users in the European Economic Area, Switzerland or the United Kingdom. Check your provider's terms before dictating sensitive information.

## 5. What Dictabo does not do

- No accounts and no sign-in.
- No analytics, advertising or tracking SDKs.
- No storage of your audio or text on our server.
- No sale or sharing of personal data with third parties for their own purposes.

## 6. Your rights and data deletion

Data stored by the app is on your device. You can delete it at any time by deleting the history and keys in the app, by clearing the app's storage in Android settings, or by uninstalling the app. Data sent to the AI providers with your own key is held by those providers under your account; contact them or use their dashboards to manage it. If you used Dictabo Cloud, you can ask us to delete the data our server keeps (section 7) by writing to [appsgpg@gmail.com](mailto:appsgpg@gmail.com); you have the rights of access, rectification, erasure and objection under the GDPR, and you can complain to your data-protection authority.

## 7. Dictabo Cloud (optional subscription)

Dictabo Cloud lets you dictate without your own API key. Only if you subscribe and select it:

- **Audio and text.** Each recording, your dictionary terms, the languages you selected and the style instructions are sent to our server (a Cloudflare Worker), which forwards them to an AI provider for transcription and cleanup and returns the text. **Our server does not store your audio or your text**; it only handles them in memory for that request. The audio is deleted from your device right afterwards, as with your own key.
- **AI providers.** We use, depending on availability and quality, OpenAI, Groq and xAI, under our own accounts and their API terms (which may include temporary retention for abuse monitoring). Which one handled a dictation is shown in your history.
- **What our server keeps.** A random installation identifier created by the app (not linked to your name, email or device), your Google Play purchase token and the subscription status and expiry date returned by Google, and usage counters (seconds dictated and number of requests per month). These are needed to check your subscription and apply the monthly allowance. Daily totals across all users are kept without any identifier.
- **Logs.** Cloudflare keeps technical logs for a few days (time, size, service used, errors), without audio or text. Like any web service, Cloudflare processes your IP address to deliver the request.
- **Google Play.** To verify your purchase, our server asks Google Play about your purchase token. Your Google account is never shared with us.
- **Retention.** Usage counters and the subscription record are deleted on request, and in any case within 12 months after your subscription ends.

Infrastructure: Cloudflare — <https://www.cloudflare.com/privacypolicy/>.

## 8. Children

Dictabo is not directed at children under 13 and does not knowingly process their data.

## 9. Changes

We will update this page if the way the app handles data changes. The date at the top shows the latest version.

---

# Dictabo — Política de privacidad (resumen en español)

Dictabo **no usa analítica ni publicidad, no tiene cuentas y no vende ni comparte tus datos**. Con tu propia clave, el audio se envía solo al servicio de transcripción que elijas (Groq, OpenAI, Mistral, xAI o Google Gemini) con tu propia clave y se borra del dispositivo justo después. Si activas la limpieza con IA, el texto se envía al servicio de limpieza que elijas (Groq, OpenAI, Anthropic o Google Gemini). Las claves API se guardan cifradas solo en tu dispositivo. El historial, el diccionario y los ajustes se quedan en el dispositivo; si exportas el historial, el archivo va solo adonde tú lo compartas. Algunos proveedores usan de otra forma los datos de sus planes gratuitos (por ejemplo, la clave gratuita de Gemini fuera del Espacio Económico Europeo): revisa sus condiciones. El servicio de accesibilidad solo lee el campo de texto activo para insertar en el cursor y nunca lee campos de contraseña. Las compras las gestiona Google Play. Con la suscripción **Dictabo Cloud**, el audio y el texto pasan por nuestro servidor (Cloudflare) hacia OpenAI, Groq o xAI y **no se guardan**; el servidor solo guarda un identificador aleatorio de instalación, el token de compra de Google Play con el estado de la suscripción y los segundos dictados al mes. Puedes pedir que lo borremos escribiendo a appsgpg@gmail.com. Puedes borrar todos los datos desde la app, borrando el almacenamiento de la app o desinstalándola. Contacto: [appsgpg@gmail.com](mailto:appsgpg@gmail.com).
