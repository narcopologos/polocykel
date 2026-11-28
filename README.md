# Polos Rullande Cykelverkstad

Sidan är en demonstrationswebbplats för Polos cykelverkstad. Backend- och AI-tjänster körs på Google Cloud Run (`project-9c4d11ac-d62d-4b8d-808`, region `europe-north1`) med Vertex AI och ren Google Application Default Credentials (ADC). Återuppringningar sparas i Firestore och synkas mot kalender som test. Ingen servicetid bokas.

## Backend och AI-anslutning

1. **GCP-resurser:** Vertex AI API och Firestore aktiveras i Google Cloud-projektet `project-9c4d11ac-d62d-4b8d-808`.
2. **Ren ADC (noll JSON-nycklar):** All backend-autentisering mot Google Cloud Platform sker uteslutande via **Application Default Credentials (ADC)**. Skapa ALDRIG manuella JSON-nycklar för tjänstekonton (`GCP_SERVICE_ACCOUNT_KEY`) och gör inga policyundantag för `iam.disableServiceAccountKeyCreation`.
3. **Driftsättning på Google Cloud Run:** Persistent backend körs på Google Cloud Run i `europe-north1` med `--allow-unauthenticated --no-iap` enligt `AUTH_STANDARD.md`. Vercel serverless-funktioner används inte för röst- eller backend-tjänster i ekosystemet.
4. **Lokal utveckling (Ubuntu/WSL2):** Körs i Ubuntu/WSL2 med lokal ADC-inloggning:
   ```bash
   gcloud auth application-default login
   export GOOGLE_CLOUD_PROJECT="project-9c4d11ac-d62d-4b8d-808"
   export GOOGLE_CLOUD_LOCATION="us-central1"
   ```

Standardmodellen för assisterad rådgivning är Vertex AI Gemini via `us-central1` / globalt endpoint.

## Anpassa Polo

Ändra verksamhetens information, Polos ton och reglerna för svar i `lib/polo-knowledge.mjs`. Texten skickas som instruktioner vid varje anrop; modellen tränas inte om och lär sig inte automatiskt av samtalen. Ta bort eller ändra befintliga begränsningar när förutsättningarna ändras, till exempel när priser eller bokning är fastställda.

Den automatiska hälsningen finns i `index.html` och återges även i instruktionerna i `lib/polo-knowledge.mjs`, så ändra båda om hälsningen ska ändras.

Samtalshistoriken hålls i webbläsaren medan sidan är öppen och de senaste meddelandena skickas med varje fråga. Konversationerna sparas inte permanent av applikationen. Efter tio svar från Polo (utöver den automatiska hälsningen) fokuserar chatten på återuppringning och avslutas senast vid svar tretton. En omladdning startar en ny session.

## Återuppringning

Kunden får information om att systemet testas och att ingen servicetid bokas, och kan därefter ange sitt telefonnummer och eventuellt namn direkt. Funktionen letar efter en ledig intern timme tisdag–lördag kl. 11–16 i kalenderns tidszon Europe/Stockholm.

1. Firestore körs i Native mode under projektet `project-9c4d11ac-d62d-4b8d-808`.
2. Cloud Run-tjänstens tilldelade tjänstekonto i `europe-north1` ges rollerna `roles/datastore.user`, `roles/aiplatform.user` och `roles/logging.logWriter`.
3. Autentisering mot kalender och databas sker via ren ADC och service account-impersonation/IAM; inga fysiska JSON-nyckelfiler (`CALENDAR_SERVICE_ACCOUNT_KEY`) skapas eller lagras.
4. Konfigurera ett loggbaserat larm i Cloud Monitoring för loggen `polo-calendar` och `jsonPayload.event="calendar_callback_failed"`, med en verifierad e-postkanal till ägaren. Kontrollera faktiskt levererade larm innan lösningen tas i bruk.

Telefonnumret och eventuellt namn sparas först i Firestore-kollektionen `polo_callbacks`. Om kalendern inte kan uppdateras får kunden ändå en bekräftelse och posten finns kvar med `calendarCreated=false`; följ upp sådana poster i Firestore. Om även loggning eller larmleverans misslyckas kontrolleras posterna. Om sparandet inte kan bekräftas ombeds kunden försöka igen eller ring/sms:a. Testhändelser är markerade som ledig tid och innehåller kontaktuppgifterna. Begränsa därför åtkomsten till både kalender och databas.
