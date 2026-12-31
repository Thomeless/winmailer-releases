# Zásady ochrany soukromí aplikace WinMailer

*English version below.*

Platí od: 31. 12. 2026  
Autor a správce aplikace: Tomáš Nesrsta (dále „autor“)  
Vydavatel v Microsoft Storu: KV-IT  
Kontakt: [github.com/Thomeless/winmailer-releases/issues](https://github.com/Thomeless/winmailer-releases/issues) (hlášení jsou veřejná, nepište do nich osobní údaje)

## Stručně

WinMailer je poštovní klient, který běží na vašem počítači. Autor nemá žádný server, přes který by vaše pošta procházela, a žádná vaše data nedostává. Aplikace neobsahuje reklamu, analytiku ani telemetrii. Data odcházejí jen službám, které si sami připojíte nebo jejichž funkci použijete.

## Jaké údaje aplikace zpracovává

- e-mailové zprávy, přílohy a složky z účtů, které přidáte,
- adresy a jména odesílatelů a příjemců,
- kalendáře, události, úkoly, připomínky a údaje o platbách nalezené ve zprávách,
- přihlašovací údaje k účtům (hesla, přihlašovací tokeny, klíče ke službám AI),
- nastavení aplikace.

Aplikace je používá jen k tomu, aby vám poštu a kalendář zobrazila, třídila, prohledávala, odesílala a upozorňovala na ně.

## Kde jsou uložené

Všechno je uložené ve vašem počítači, ve vašem uživatelském účtu Windows. Databáze s poštou je šifrovaná (SQLCipher). Její klíč, hesla a přihlašovací tokeny jsou ve Správci pověření Windows. Otevřené přílohy se dočasně ukládají jako nešifrované soubory do dočasné složky aplikace.

## Komu se údaje předávají

**Vašim poskytovatelům pošty a kalendáře.** Aplikace se připojuje k serverům účtů, které přidáte (například Google, Microsoft, Seznam, iCloud nebo vlastní server), aby stahovala a odesílala poštu a synchronizovala kalendáře. Pro tyto služby platí jejich vlastní zásady.

**Službě umělé inteligence, jen když ji zapnete.** Funkce AI jsou volitelné a bez vašeho nastavení nepracují. Vyberete si službu a schránky, které smí zpracovávat.
- *Přímé napojení klíčem* (Anthropic, OpenAI, Google Gemini, Mistral, xAI, DeepSeek, Groq, OpenRouter nebo jiná vámi zadaná služba): aplikace jí posílá obsah zpráv z povolených schránek, potřebné údaje o nich a při dotazu i text příloh. Po zapnutí to dělá i sama na pozadí, když třídí novou poštu nebo pracují vaši agenti.
- *Asistent v počítači* (například Claude Desktop): může si zprávy z povolených schránek vyžádat přes místní spojení a zpracovat je u svého poskytovatele.
- *Model ve vašem počítači* (Ollama, LM Studio): data počítač neopouštějí.

Jak poskytovatel s daty naloží, určují jeho podmínky. AI jen navrhuje; sama nic neodešle ani nesmaže. Souhlas odvoláte vypnutím AI nebo odebráním schránky v nastavení.

**Dalším službám, jen při použití dané funkce:**
- *Obrázky a písma ve zprávách* se stahují ze serverů odesílatele, jen když je načtete nebo si jejich načítání zapnete. Odesílatel tím může zjistit, že jste zprávu otevřeli, a vaši IP adresu.
- *Odhlášení odběru* pošle po vašem potvrzení žádost odesílateli.
- *Vyhledání klíče OpenPGP* se na vaše kliknutí zeptá domény příjemce a serveru keys.openpgp.org na jeho e-mailovou adresu.
- *Hledání podle významu* po zapnutí stáhne jazykový model ze serveru Hugging Face. Samotné hledání probíhá v počítači.
- *Odebírané kalendáře* se stahují z adresy, kterou zadáte.
- *Kontrola aktualizací* se ptá serveru GitHub na nejnovější verzi. Ve verzi z Microsoft Storu je vypnutá.

Každá z těchto služeb vidí vaši IP adresu, jak je u internetového spojení běžné.

Autor vaše údaje neprodává, nepředává inzerentům a nepoužívá k trénování modelů AI.

## Údaje z účtů Google

Údaje získané přes rozhraní Google používá WinMailer jen k funkcím, které vidíte v aplikaci. Jejich použití a předávání se řídí [zásadami Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy) včetně požadavků na omezené použití (Limited Use). Službě AI se předají, jen když ji zapnete a schránku jí povolíte.

## Microsoft Store

Pokud aplikaci získáte z Microsoft Storu, zpracovává Microsoft údaje o instalaci podle [svých zásad](https://privacy.microsoft.com/privacystatement). Autorovi může poskytnout souhrnné statistiky a hlášení o pádech aplikace.

## Jak dlouho se údaje uchovávají a jak je smazat

Údaje zůstávají v počítači, dokud je nesmažete. Odebráním účtu v nastavení smažete jeho staženou poštu a přihlašovací údaje; zprávy na serveru poskytovatele zůstanou. Odinstalací verze z Microsoft Storu se smaže i její databáze. Zbylé položky ve Správci pověření Windows (mají v názvu „WinMailer“) můžete odstranit ručně. Přístup k účtu Google nebo Microsoft odvoláte také v nastavení zabezpečení daného účtu.

Autor vaše data nemá, proto je nemůže zobrazit, opravit ani smazat za vás. S dotazy k soukromí nebo ke svým právům se můžete obrátit na kontakt uvedený výše, případně na Úřad pro ochranu osobních údajů (www.uoou.gov.cz).

## Děti

Aplikace není určená dětem mladším 13 let.

## Změny

Při změně funkcí autor tyto zásady upraví a změní datum na začátku.

---

# WinMailer Privacy Policy

Effective: 31 December 2026  
Author and publisher: Tomáš Nesrsta (the "author")  
Microsoft Store publisher: KV-IT  
Contact: [github.com/Thomeless/winmailer-releases/issues](https://github.com/Thomeless/winmailer-releases/issues) (issues are public, do not include personal data)

## In short

WinMailer is an e-mail client that runs on your computer. The author operates no server your mail passes through and receives none of your data. The app contains no advertising, analytics or telemetry. Data is sent only to services you connect yourself or whose features you use.

## What the app processes

- e-mail messages, attachments and folders of the accounts you add,
- names and addresses of senders and recipients,
- calendars, events, tasks, reminders and payment details found in messages,
- sign-in data (passwords, sign-in tokens, keys for AI services),
- app settings.

The app uses them only to show, sort, search and send your mail and calendar and to notify you about them.

## Where it is stored

Everything is stored on your computer, in your Windows user account. The mail database is encrypted (SQLCipher). Its key, passwords and sign-in tokens are kept in Windows Credential Manager. Attachments you open are temporarily saved as unencrypted files in the app's temporary folder.

## Who receives data

**Your mail and calendar providers.** The app connects to the servers of the accounts you add (for example Google, Microsoft, Seznam, iCloud or your own server) to download and send mail and to synchronise calendars. Their own policies apply.

**An AI service, only if you turn it on.** AI features are optional and do nothing until you set them up. You choose the service and the mailboxes it may process.
- *Direct connection with a key* (Anthropic, OpenAI, Google Gemini, Mistral, xAI, DeepSeek, Groq, OpenRouter or another service you enter): the app sends it the content of messages from the allowed mailboxes, related details and, when you ask about them, the text of attachments. Once turned on, this also happens in the background when new mail is sorted or your agents run.
- *An assistant on your computer* (for example Claude Desktop) can request messages from the allowed mailboxes over a local connection and process them with its provider.
- *A model on your computer* (Ollama, LM Studio): the data does not leave the computer.

The provider's terms determine how it handles the data. AI only makes suggestions; it never sends or deletes anything on its own. You withdraw consent by turning AI off or removing the mailbox in settings.

**Other services, only when you use the feature:**
- *Pictures and fonts in messages* are loaded from the sender's servers only when you load them or turn automatic loading on. The sender may learn that you opened the message, and your IP address.
- *Unsubscribing* sends a request to the sender after you confirm it.
- *Looking up an OpenPGP key* asks, when you click, the recipient's domain and keys.openpgp.org about the recipient's e-mail address.
- *Search by meaning*, once turned on, downloads a language model from Hugging Face. The search itself runs on your computer.
- *Subscribed calendars* are downloaded from the address you enter.
- *Update checks* ask GitHub for the latest version. They are disabled in the Microsoft Store version.

Each of these services sees your IP address, as with any internet connection.

The author does not sell your data, share it with advertisers or use it to train AI models.

## Google account data

WinMailer uses data received from Google APIs only for features visible in the app. Its use and transfer of that data adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. The data is passed to an AI service only if you turn it on and allow the mailbox.

## Microsoft Store

If you get the app from the Microsoft Store, Microsoft processes installation data under [its own privacy statement](https://privacy.microsoft.com/privacystatement) and may give the author aggregate statistics and crash reports.

## Retention and deletion

Data stays on your computer until you delete it. Removing an account in settings deletes its downloaded mail and sign-in data; messages on the provider's server remain. Uninstalling the Microsoft Store version also deletes its database. Remaining entries in Windows Credential Manager (their names contain "WinMailer") can be removed by hand. You can also revoke access in the security settings of your Google or Microsoft account.

The author does not hold your data and therefore cannot view, correct or delete it for you. For questions about privacy or your rights use the contact above; you may also contact your data protection authority.

## Children

The app is not intended for children under 13.

## Changes

When features change, the author updates this policy and the date at the top.
