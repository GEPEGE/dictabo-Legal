---
title: Dictabo — Privacy Policy
---

# Dictabo — Privacy Policy

*Last updated: 17 December 2026*

Dictabo ("the app") is a voice-dictation app for Android published by appsgpg (contact: [appsgpg@gmail.com](mailto:appsgpg@gmail.com)). This policy explains what data the app handles and why. In short: **Dictabo has no servers of its own, does not collect analytics and does not sell or share your data.** Your voice goes only to the transcription service you choose, using your own API key.

## 1. Data the app processes

| Data | What happens | Where it goes |
|---|---|---|
| **Voice recordings** | Recorded only while you dictate. Sent to the transcription service you selected (Groq, OpenAI, Mistral, xAI or Google Gemini) and **deleted from the device immediately afterwards**, whether the request succeeds or fails. | Your chosen provider, with your API key. |
| **Transcribed text** | If you enable "AI cleanup", the transcript (and the words in your personal dictionary) is sent to the cleanup provider you selected (Groq, OpenAI, Anthropic or Google Gemini) to remove fillers and fix punctuation. The result is inserted into the text field you are using. | Your chosen provider, with your API key. |
| **API keys** | Stored only on your device, encrypted with the Android Keystore (AES-256-GCM). Sent only to the matching provider to authenticate your requests. | Your device and the matching provider. |
| **Personal dictionary, styles and settings** | Stored only on your device. Dictionary terms are sent as spelling hints together with each dictation. | Your device (and your provider, as hints). |
| **Dictation history** | Optional. Kept only on your device for 24 hours (default), always, or not at all, as you choose. You can delete it at any time. If you use "Export history", the app creates a file and hands it to the Android share menu; it goes only where you choose to send it. | Your device (and wherever you choose to share an export). |
| **Purchase status** | The one-time unlock is processed by Google Play. The app only receives the purchase status from Google Play to unlock features. | Google Play. |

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

- No accounts, no sign-in, no servers operated by us.
- No analytics, advertising or tracking SDKs.
- No sale or sharing of personal data with third parties for their own purposes.

## 6. Your rights and data deletion

All data stored by the app is on your device. You can delete it at any time by deleting the history and keys in the app, by clearing the app's storage in Android settings, or by uninstalling the app. Data sent to the AI providers is held by those providers under your account; contact them or use their dashboards to manage it. For any question, write to [appsgpg@gmail.com](mailto:appsgpg@gmail.com).

## 7. Children

Dictabo is not directed at children under 13 and does not knowingly process their data.

## 8. Changes

We will update this page if the way the app handles data changes. The date at the top shows the latest version.

---

# Dictabo — Política de privacidad (resumen en español)

Dictabo **no tiene servidores propios, no usa analítica ni publicidad y no vende ni comparte tus datos**. El audio se envía solo al servicio de transcripción que elijas (Groq, OpenAI, Mistral, xAI o Google Gemini) con tu propia clave y se borra del dispositivo justo después. Si activas la limpieza con IA, el texto se envía al servicio de limpieza que elijas (Groq, OpenAI, Anthropic o Google Gemini). Las claves API se guardan cifradas solo en tu dispositivo. El historial, el diccionario y los ajustes se quedan en el dispositivo; si exportas el historial, el archivo va solo adonde tú lo compartas. Algunos proveedores usan de otra forma los datos de sus planes gratuitos (por ejemplo, la clave gratuita de Gemini fuera del Espacio Económico Europeo): revisa sus condiciones. El servicio de accesibilidad solo lee el campo de texto activo para insertar en el cursor y nunca lee campos de contraseña. Las compras las gestiona Google Play. Puedes borrar todos los datos desde la app, borrando el almacenamiento de la app o desinstalándola. Contacto: [appsgpg@gmail.com](mailto:appsgpg@gmail.com).
