# Admidio Community Security Standard / Sicherheitsstandard

Version: 1.0 (proposal / Entwurf)

[English](#english) · [Deutsch](#deutsch)

## English

### Scope

This standard applies to repositories owned by Admidio Community. Use GitHub Free and versioned reusable CI workflows. Paid security products, trials and additional usage beyond the approved allowance require a separate decision. Do not change repository visibility merely to enable security features.

| Control | Public | Private |
| --- | --- | --- |
| Dependency graph and Dependabot alerts | Enable | Enable |
| Dependabot security updates | Enable | Enable |
| Malware alerts | Enable where available | Enable where available |
| GitHub secret scanning and push protection | Enable | Applicable paid product required |
| CodeQL default setup | Enable for supported languages | Applicable paid product required |
| Private vulnerability reporting | Enable | Use a restricted reporting channel |
| Shared security and quality workflows | Apply when relevant | Apply when relevant |

### Setup

Apply **AC Security Standard - Public** to existing and newly created public repositories. Default setup detects supported languages; verify completed scans where supported code exists. Documentation-only repositories may have no CodeQL results. PHP is not supported by CodeQL: use Semgrep for security analysis and PHPStan and automated tests for code quality. Psalm taint analysis and Composer audit depend on the appropriate configuration or lockfile.

For private repositories, use Settings → Advanced Security → Dependency graph, Dependabot alerts, security updates, and malware alerts where available. The private configuration remains a reference only: automatic assignment was rejected without a paid license. Do not activate a subscription to retry. Use the shared security workflows instead of paid native scanning. Standard GitHub-hosted runners for public repositories are free; monitor the private Actions allowance.

### Workflow and review requirements

- Use versioned reusable workflows from [admidio-plugin-workflows](https://github.com/Admidio-Community/admidio-plugin-workflows). Review changes before updating the version.
- Where applicable, scan pull requests, default-branch pushes and on a schedule. Use least-privilege permissions and pinned actions. Never expose tokens or private scan results in public artifacts or logs.
- Run Gitleaks for committed secrets, Semgrep for security findings and Composer audit where a lockfile exists. Document skipped checks. A skipped or failed scan is not evidence of security.
- Treat scan errors as failures. Review advisory findings, document false positives with evidence, and resolve or explicitly approve remaining risks before releasing. Do not automatically dismiss alerts or merge dependency updates.
- Use pull requests and peer review; enforce branch protection in public repositories where available. In private repositories on GitHub Free, follow the same review process even if GitHub cannot enforce it.
- Check new and transferred repositories manually. Review the security dashboard and CI results after setup, after visibility changes and before releases. Keep public and private baselines separate. Configurations are initially not enforced to permit repository-specific exceptions; document exceptions and review them with maintainers.

## Deutsch

### Geltungsbereich

Dieser Standard gilt für Repositories der Admidio Community. GitHub Free und versionierte wiederverwendbare CI-Workflows nutzen. Kostenpflichtige Sicherheitsprodukte, Testabonnements und zusätzliche Nutzung über das freigegebene Kontingent hinaus erfordern eine gesonderte Entscheidung. Die Sichtbarkeit eines Repositorys nicht lediglich zur Aktivierung einer Sicherheitsfunktion ändern.

| Maßnahme | Öffentlich | Privat |
| --- | --- | --- |
| Dependency Graph und Dependabot-Warnungen | Aktivieren | Aktivieren |
| Dependabot-Sicherheitsupdates | Aktivieren | Aktivieren |
| Malware-Warnungen | Aktivieren, sofern verfügbar | Aktivieren, sofern verfügbar |
| GitHub Secret-Scanning und Push Protection | Aktivieren | Entsprechendes kostenpflichtiges Produkt erforderlich |
| CodeQL Default Setup | Für unterstützte Sprachen aktivieren | Entsprechendes kostenpflichtiges Produkt erforderlich |
| Vertrauliche Schwachstellenmeldung | Aktivieren | Geschützten Meldeweg nutzen |
| Zentrale Sicherheits- und Qualitäts-Workflows | Bei Relevanz einsetzen | Bei Relevanz einsetzen |

### Einrichtung

**AC Security Standard - Public** auf bestehende und neu erstellte öffentliche Repositories anwenden. Das Default Setup erkennt unterstützte Sprachen; abgeschlossene Scans bei vorhandenem unterstütztem Code prüfen. Reine Dokumentations-Repositories können ohne CodeQL-Ergebnisse bleiben. PHP wird von CodeQL nicht unterstützt: Semgrep für Sicherheitsanalyse, PHPStan und automatisierte Tests für Codequalität einsetzen. Psalm-Datenflussanalyse und Composer Audit setzen die jeweilige Konfiguration beziehungsweise Lockdatei voraus.

Private Repositories einzeln einrichten: Settings → Advanced Security → Dependency Graph, Dependabot-Warnungen, Sicherheitsupdates und Malware-Warnungen, soweit verfügbar. Die private Konfiguration dient nur als Referenz: Die automatische Zuordnung wurde ohne kostenpflichtige Lizenz abgelehnt. Kein Abonnement zur erneuten Zuordnung aktivieren. Statt kostenpflichtigem nativem Scanning die zentralen Sicherheits-Workflows nutzen. Standard-GitHub-Runner sind bei öffentlichen Repositories kostenlos; das private Actions-Kontingent überwachen.

### Anforderungen an Workflows und Reviews

- Versionierte wiederverwendbare Workflows aus [admidio-plugin-workflows](https://github.com/Admidio-Community/admidio-plugin-workflows) einsetzen. Änderungen vor einem Versionswechsel prüfen.
- Bei Relevanz Pull Requests, Pushes auf den Standardbranch und zeitgesteuert prüfen. Minimale Workflow-Berechtigungen und fest referenzierte Actions nutzen. Keine Tokens oder privaten Scan-Ergebnisse in öffentlichen Artefakten oder Protokollen offenlegen.
- Gitleaks für eingecheckte Geheimnisse, Semgrep für Sicherheitsbefunde und Composer Audit bei vorhandener Lockdatei einsetzen. Übersprungene Prüfungen dokumentieren. Übersprungene oder fehlgeschlagene Prüfungen sind kein Sicherheitsnachweis.
- Scanfehler als Fehler behandeln. Hinweisende Befunde bewerten, Fehlalarme nachvollziehbar dokumentieren und verbleibende Risiken vor Veröffentlichung beheben oder ausdrücklich freigeben. Warnungen nicht automatisch verwerfen und Abhängigkeitsupdates nicht automatisch mergen.
- Pull Requests und Vier-Augen-Prinzip nutzen; bei öffentlichen Repositories verfügbaren Branch-Schutz durchsetzen. Bei privaten Repositories unter GitHub Free denselben Review-Prozess auch ohne technische Durchsetzung einhalten.
- Neue und übertragene Repositories manuell prüfen. Sicherheitsübersicht und CI-Ergebnisse nach Einrichtung, Sichtbarkeitswechseln sowie vor Veröffentlichungen kontrollieren. Öffentlichen und privaten Basisschutz getrennt halten. Die Konfigurationen werden zunächst nicht erzwungen, um repositoriespezifische Ausnahmen zu ermöglichen; diese dokumentieren und mit den Maintainern bewerten.

## References / Referenzen

- [Shared CI and security workflows / Zentrale CI- und Sicherheits-Workflows](https://github.com/Admidio-Community/admidio-plugin-workflows)
- [GitHub: CodeQL and supported languages / CodeQL und unterstützte Sprachen](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning)
- [GitHub: Default code scanning setup / Code-Scanning-Default-Setup](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configure-code-scanning)
- [GitHub: Custom security configurations / Benutzerdefinierte Sicherheitskonfigurationen](https://docs.github.com/en/code-security/how-tos/secure-at-scale/configure-organization-security/establish-complete-coverage/create-custom-configuration)
