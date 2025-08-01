easyCore ist eine geteilte Bibliothek (Shared Resource) für FiveM-Server, die auf dem ESX-Framework aufbaut. Sie stellt eine Sammlung von zentralen und wiederverwendbaren Funktionen bereit, um die Entwicklung anderer Ressourcen zu beschleunigen und zu standardisieren.

Features
--------

*   **Leistungsstarkes Logging-System**: Konfigurierbares Logging in Dateien, die Konsole und an Discord-Webhooks mit verschiedenen Log-Levels (debug, info, warning, error).
    
*   **Automatisierte Event-Logs**: Protokolliert Server- und txAdmin-Events (z.B. playerConnecting, onResourceStart, playerBanned) automatisch an separate Webhooks.
    
*   **Abstrahierte Datenbankfunktionen**: Vereinfachter und sicherer Zugriff auf die Datenbank (oxmysql) für Abfragen und Transaktionen.
    
*   **Benachrichtigungssystem**: Ein Wrapper, der gängige Benachrichtigungssysteme wie okokNotify oder die Standard-ESX-Benachrichtigungen unterstützt.
    
*   **Server-seitiges Caching**: Ein Mechanismus zum Zwischenspeichern von client-spezifischen Daten auf dem Server, um Datenbankabfragen zu reduzieren.
    
*   **Hilfsfunktionen (Utils)**: Eine umfangreiche Sammlung von Helferfunktionen für Aufgaben wie das Generieren von GUIDs, das Klonen von Tabellen, das Prüfen von Listen und mehr.
    
*   **Datei- und Ordner-Management**: Serverseitige Funktionen zum Lesen, Schreiben, Kopieren und Löschen von Dateien sowie zum automatischen Entfernen alter Log-Dateien.
    

Dependencies
------------

Für den Betrieb von easyCore müssen die folgenden Ressourcen auf deinem Server installiert und gestartet sein:

*   es\_extended
    
*   oxmysql
    

Installation
------------

1.  Lade das easyCore-Verzeichnis herunter.
    
2.  Platziere den easyCore-Ordner in deinem resources-Verzeichnis.
    
3.  Code-Snippetensure es\_extendedensure oxmysqlensure easyCore
    
4.  Passe die Konfigurationsdateien im shared/Config/-Ordner an deine Bedürfnisse an.
    

Konfiguration
-------------

Die gesamte Konfiguration findet im shared/Config/-Verzeichnis statt.

### shared/Config/Logger/config.lua

Hier werden die Grundeinstellungen des Loggers vorgenommen:

*   Config.Logger.ServerLog.Enable: Aktiviert oder deaktiviert das gesamte serverseitige Logging.
    
*   Config.Logger.ServerLog.LogFile.LogLevel: Legt den minimalen Log-Level für einzelne Log-Dateien fest.
    
*   Config.Logger.ServerLog.Console.LogLevel: Legt den minimalen Log-Level für die Server-Konsole fest.
    
*   Config.Logger.ServerLog.EnableWebhooks: Aktiviert das Senden von Standard-Logs an Discord.
    
*   Config.Logger.ServerLog.EnableEventWebhooks: Aktiviert das Senden von Event-Logs (z.B. playerConnecting) an Discord.
    
*   Config.Logger.ServerLog.EnableAutoLogFileDelete: Aktiviert das automatische Löschen von alten Log-Dateien nach der in EnableAutoLogFileDeleteTimeInHours definierten Zeit.
    

### shared/Config/Logger/config-webhooks.lua

Hier werden die Discord-Webhooks konfiguriert:

*   Config.Logger.WebhookLogLevel: Definiert den minimalen Log-Level, ab dem eine Nachricht an einen Standard-Webhook gesendet wird.
    
*   Config.Logger.Webhooks: Eine Tabelle, in der du für jede Ressource eine eigene Webhook-URL hinterlegen kannst.
    
*   Config.Logger.EventWebhooks: Eigene Webhooks für spezifische Server- oder txAdmin-Events.
    

### shared/Config/configBlacklists.lua

Diese Datei enthält Listen mit Wörtern, die gefiltert werden sollen:

*   Config.Blacklists.LogMessageBlackList: Verhindert, dass bestimmte Begriffe in den Logs erscheinen.
    
*   Config.Blacklists.ForbiddenInChat: Liste verbotener Wörter für den Ingame-Chat.
    

API Usage & Examples
--------------------

Um die Funktionen von easyCore in deinen eigenen Skripten zu nutzen, musst du zuerst das Core-Objekt importieren. Dies funktioniert sowohl client- als auch serverseitig identisch.

Lua

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   EasyCore = exports['easyCore']:getCore()   `

### Logger

Der Logger ist eine der Kernfunktionen. Du kannst Nachrichten mit verschiedenen Prioritäten loggen.

**Beispiel:**

Lua

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   Citizen.CreateThread(function()      -- Generiert eine einzigartige ID für diese Anfrage/diesen Vorgang      local requestId = EasyCore.Utils.Guid()      -- Loggt eine Fehlermeldung      EasyCore.Logger.LogError(          GetCurrentResourceName(), -- Name der aktuellen Ressource          requestId,           ("Spieler %s hat einen Fehler im Menü %s verursacht!"):format(GetPlayerName(PlayerId()), "SpielerMenü")      )      -- Loggt eine Info-Nachricht      EasyCore.Logger.LogInfo(GetCurrentResourceName(), requestId, "Menü erfolgreich geöffnet.")  end)   `

### Notifications

Das Benachrichtigungssystem ist ein Wrapper, der je nach Konfiguration in config.lua entweder okokNotify oder die Standard-ESX-Benachrichtigungen verwendet.

**Beispiel (Serverseitig):**

Lua

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   -- Zeigt eine Erfolgsmeldung für einen bestimmten Spieler an  EasyCore.Notifications.Success(source, "Erfolg", "Aktion wurde erfolgreich ausgeführt!", 5000, true)  -- Zeigt eine Fehlermeldung an  EasyCore.Notifications.Error(source, "Fehler", "Aktion fehlgeschlagen!", 5000, true)   `

### Database (Server-side)

Stellt einfache Funktionen zur Interaktion mit der Datenbank bereit.

**Beispiel:**

Lua

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   local sql = "SELECT * FROM users WHERE id = ?"  local params = { 1 }  local result = EasyCore.DB.QueryExecut(sql, params)  if result.IsQueryExecuteSuccess and result.QueryResult[1] then      print("Benutzer gefunden:", json.encode(result.QueryResult[1]))  else      print("Fehler bei der Datenbankabfrage:", result.Error)  end   `

### Utils

easyCore bietet viele nützliche Hilfsfunktionen, die du in deinen Skripten verwenden kannst.

**Beispiel:**

Lua

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   -- Eine einzigartige ID generieren  local newId = EasyCore.Utils.Guid()  -- Prüfen, ob eine Tabelle leer ist  local myTable = {}  if not EasyCore.Utils.CheckTableCountNotZero(myTable) then      print("Die Tabelle ist leer.")  end  -- Prüfen, ob ein Wert in einer Tabelle enthalten ist  local allowedJobs = { "police", "ambulance" }  if EasyCore.Utils.Contains(allowedJobs, "police") then      print("Der Job 'police' ist erlaubt.")  end   `