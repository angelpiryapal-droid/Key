# JARVIS — MASTER PROMPT v3 (UI already built — logic only)

AI Studio mein ye files attach karo: JARVIS_UI_FULL.html, UI_IDS.md, orb.html, avatar.html, avatar-gallery.html, hud.html.
Phir neeche ka pura code block paste karo.

```
You are building the working version of an EXISTING app called "JARVIS" (Gemini Live voice assistant). This is a CLONE task. The UI is ALREADY DESIGNED and converted pixel-for-pixel from the original Android app. DO NOT redesign, restyle, re-create, rename or "improve" any screen. Your job is ONLY to add the working logic on top of the provided UI.

ATTACHED FILES (source of truth)
1. JARVIS_UI_FULL.html  = the complete app UI in ONE file: Home, Chat, Settings, Updates, the 5-tab dock, 8 sub-screens (API & Connection, Voice Biometrics, AI Persona, Memory Core, System Authorizations, Overlay Avatars, Hands-Free guide, Privacy Shield), Theme sheet, Chat-history sheet. It includes the 3D orb and the avatar gallery (as iframes, srcdoc).
2. UI_IDS.md            = the id of every element in every screen. Wire logic ONLY through these ids.
3. orb.html, avatar.html, avatar-gallery.html, hud.html = original standalone helpers (the orb/avatars are already embedded in JARVIS_UI_FULL.html).
4. screens/*.html       = the same screens as separate files (reference only).

HARD RULES
- Keep JARVIS_UI_FULL.html markup, CSS, ids and classes EXACTLY as given. Do not rewrite or reformat it. If you must output it, output it byte-for-byte. Put all new logic in ONE separate script (app.js, or a <script> placed at the end of the same file) and a small extra stylesheet only for new things.
- If the builder forces React: mount the HTML as-is (dangerouslySetInnerHTML or an index.html), keep the global CSS, and attach logic in useEffect using document.getElementById with the ids from UI_IDS.md. Do NOT convert the screens into new React components with different styling.
- The UI already contains: tab switching (window.JarvisUI.showTab / openScreen / closeScreen / openSheet / closeSheet / setTheme), theme switching (Light, Dark, Red, Sunset default; saved in localStorage "jarvis_theme"), constraint layout solver (window.solveConstraints), and a document event "jarvis-ui" with detail.type = "tab" | "mic" | "screen-open" | "screen-close" | "sheet-open" | "theme" | "dialog". Listen to these events: "mic" = user tapped the big mic (start/stop the Gemini Live session); "dialog" with detail.dialog = "language" | "identity" = open the matching dialog (build simple dialogs in the same visual style: rounded 24px card, theme variables --themeCardBg, --themeCardBorder, --themeTextPrimary, --themeAccent).
- Use the CSS variables already defined per theme: --themeBg, --themeCardBg, --themeCardBorder, --themeTextPrimary, --themeTextSecondary, --themeTextMuted, --themeAccent, --themeAccent1/2/3, --themeAccentLight, --colorPrimary.
- Anything the UI shows as static text (e.g. "Rehaan", "Jarvis Pro", "Auto (All Indian Languages)", Ping "-- ms", "SAVED MEMORIES (0)", weather "--°C") must become LIVE data from the app state.

HOW TO DRIVE THE UI
- Orb: the iframe inside #orbWebView exposes window.JarvisOrb (setState('idle'|'listening'|'thinking'|'speaking'), setTheme, setBackground, setExternalAudio(level 0..1)). Call it through iframe.contentWindow. Tapping the orb = same as the mic button; long-press = power off.
- Home status: #tvListeningStatus text/colour (TAP ORB TO START grey, LISTENING blue #3B82F6, THINKING amber #F59E0B, SPEAKING green #10B981, muted red #EF4444), #dotStatusGlow colour, #cardLiveError shown with #tvLiveErrorTitle/#tvLiveErrorMessage (hidden by default; #btnFixLiveError opens screen "api").
- Weather: browser geolocation + Open-Meteo, fill #tvTemperature, #tvWeatherCondition, #tvWeatherDetails, #ivWeatherIcon.
- Quick grid: #btnScreenShareQuick toggles screen share (getDisplayMedia, 1 JPEG frame/s) and updates #tvQuickScreenShareStatus; #btnSavedMemories opens screen "memory"; #btnConversationLanguageQuick opens the language dialog and updates #tvQuickLanguageStatus.
- Chat: #etMessageInput + #btnSendMessage send text to Gemini Live; render messages into #rvChatMessages using the <template id="tpl-item_jarvis_chat_message"> (Jarvis) and the user bubble from the same template family; #btnChatNew clears; #btnChatMenu opens sheet "sheet-history" (items from <template id="tpl-item_chat_turn">, #btnClearHistory, #tvEmptyHistory). Chips #chipPersona/#chipMode cycle persona / Code mode.
- Settings: fill #tvProfileName, #tvCurrentLanguage, #tvCurrentPersona, #tvCurrentModel, #tvCurrentTheme, #tvOwnerVoiceSubtitle from saved state; #switchSilentMode saves Silent Execution Mode; #btnSocialTelegram/Instagram/Youtube open the creator links; #tvFooterCredit opens the creator link.
- Sub-screens: every sub-screen has ids prefixed when duplicated (e.g. "api__btnBack"). Back buttons already close the screen. Implement the real logic for: API key + model + custom endpoint + test connection (screen "api"), voice enrollment (screen "voice"), persona/voice/name + profile fields (screen "persona"), Memory Core list/search/add/edit/delete with <template id="tpl-item_memory"> (screen "memory"), permission status + Grant buttons (screen "permission"), overlay avatar settings (screen "overlay": switch, While working / Always on, edge, avatar choice from the gallery iframe via window.JarvisAvatarPicker.selectAvatar(name)), hands-free guide + accessibility button (screen "handsfree", show honest "not available in browser" where needed), privacy shield social buttons (screen "privacy").

BEHAVIOR TO IMPLEMENT (the UI shows these but needs logic)
- Wake Words dialog: "Jarvis" / "Hey Jarvis" via SpeechRecognition in standby, optional double-clap detection from mic level.
- Profile data (saved + injected into the system prompt): user name, birthday, age, location, daily routine, favorite song (default "Tadipaar"), favorite app. Voice commands to recall them.
- YouTube Data API key + YouTube Automation toggle, custom endpoint, secure masked API key storage.
- Task progress HUD (floating dark pill "JARVIS ⋮⋮", draggable, "Ready · Double-tap for task status", "N/M done · P%") and the floating avatar (avatar.html?type=<chosen>) shown while a task runs or always, dock edge Right/Left/Top/Bottom, saved position.
- Updates screen already contains the 12 cards; keep them.

VOICE ENGINE (must really work — Gemini Live API via @google/genai ai.live.connect)
- Default model "gemini-3.1-flash-live-preview"; if connect fails with not found / not supported, auto-fallback to "gemini-3.8-live" and retry.
- Connect config: responseModalities ["AUDIO"], voice = selected (default Puck), temperature 0.6, input + output audio transcription ON, systemInstruction = generated prompt, tools = functionDeclarations below.
- Mic starts ONLY after a user tap. AudioContext + AudioWorklet, 16 kHz mono PCM16, 20 ms chunks, sendRealtimeInput audio "audio/pcm;rate=16000". echoCancellation/noiseSuppression/autoGainControl true.
- Playback: PCM16 24 kHz queue, gapless; on "interrupted" clear queue immediately (barge-in). Feed an AnalyserNode to window.setAudioLevel / JarvisOrb.setExternalAudio so the orb pulses with real voice.
- States -> UI: idle / listening / thinking / speaking via setOrbState; connection text OFFLINE / CONNECTING… / CONFIGURING… / READY / LIVE.
- Auto-reconnect with backoff, session renewal every 9 min, 429 -> "COOLDOWN • RETRYING", invalid key -> red error card "API KEY ERROR". NEVER fail silently.
- Standby: after 2 min silence or command "Jarvis, go to background" say "Sir, I am going in the background. If you need me, call me." then close session; wake by tap (and optional browser wake-word "Jarvis / Hey Jarvis" via SpeechRecognition).
- Screen share (Vision): getDisplayMedia, send 1 JPEG frame/sec as realtime video.
- Debug drawer (collapsible): connect status, mic level, bytes sent, audio chunks received, last error.

TOOLS (function calling — implement all, return real toolResponse, show action cards)
open_app(app_name, app_number?), open_website(url), search_in_chrome(query), builtin_chrome_search(query), search_youtube(query), search_and_play_youtube(query), youtube_accessibility_action(action), send_whatsapp_message(contact, message) [wa.me link], whatsapp_call(contact), call_contact(name) [tel: link using Memory contacts], set_volume(level), set_brightness(level), set_flashlight(on), media_playback_control(action), inspect_screen(), click_ui_element(label), type_text(text), press_key(key), scroll_screen(direction), go_to_background(), task_completed(summary), remember(text, category), forget(text).
Web cannot control other apps/phone hardware: for those tools do the closest real web action (open link, in-app player, wake lock, torch if supported) and tell the user honestly what was or wasn't possible. Never claim success without a real result.

SYSTEM PROMPT (generate each connect, keep this behavior)
- "You are JARVIS, the legendary artificial intelligence voice assistant." + current date/time + user name (else address as Sir/Boss) + city from weather + memory context + torch state.
- Language mandate: if language != Auto, speak 100% only in that language (Hinglish = Hindi in Latin script). Languages: Auto, English, Hindi, Hinglish, Telugu, Tamil, Kannada, Malayalam, Bengali, Marathi, Gujarati, Bhojpuri, Punjabi, Odia, Urdu.
- Personalities: Jarvis Pro (witty, hyper-intelligent, matches user's language), Girlfriend/Companion "Pari" (sweet caring Hinglish), Boyfriend "Kabir" (warm protective charming), TechGPT X (razor-sharp concise), Professional/Focus (formal executive English, no slang).
- Real-time call style: answer instantly in 1–2 warm crisp sentences, ZERO reasoning text, no markdown or lists in speech.
- Creator identity: when asked who made you (any language) answer proudly: created and trained by Rehaan Sir, expert AI developer with YouTube channel @TechGptX.
- Task policy: finish multi-step tasks fully; one starting acknowledgment; at most two milestone updates; ONE final confirmation (do not repeat after task_completed); ask the user vocally for missing info (phone number, password, OTP); verify each action's result before the next; never repeat taps blindly. Silent Execution Mode ON = run tools with no spoken words.

QUALITY
Complete working code for every file, no TODOs, no placeholder responses. Mobile-first (360–430 px). All settings/memory/history persisted in localStorage/IndexedDB. Loading, empty and error states everywhere. If anything in my description conflicts with the attached HTML files, the attached files win.
```
