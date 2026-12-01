# AGENTS.md

This Mule extension builds encoded RFC 2822 email content for callers such as the Google Email API.

## Build and verification

- Use Java 8 and the checked-in wrapper: `./mvnw verify` mirrors the test stage of `Build` in `.github/workflows/build.yml`. Check `Build` on the PR.
- `src/test/java/com/avioconsulting/mule/email/util/MuleEmailUtilModuleOperationsTestCase.java` and `src/test/resources/test-email-utility-config.xml` exercise the Mule extension without sending email.

## Consumer contract

- `src/main/java/com/avioconsulting/mule/email/util/internal/MuleEmailUtilModuleOperations.java` defines the operation; `src/main/java/com/avioconsulting/mule/email/util/api/processor/` defines its public input classes.
- Ask before changing message encoding, recipient handling, or attachment and content-type inputs. A caller can depend on both the Mule operation interface and the decoded message structure.

## AI issue triage and fixes

- Use `bug` for malformed output or other incorrect behavior, `enhancement` for new capabilities, and `question` for usage. Use `need information` for incomplete reports and `ai-triaged` once classified, where available.
- Request module, Mule runtime, and Java versions; minimal sanitized operation configuration; content type and character set; and expected versus observed decoded MIME headers or body. Use dummy addresses, synthetic bodies, and harmless attachments. Do not attach real email, credentials, or tokens.
- Extend the local operations test for encoding changes and verify the decoded output, including attachment metadata when relevant.
