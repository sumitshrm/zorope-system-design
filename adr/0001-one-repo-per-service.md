# One repository per service or app

**Status:** accepted, 26 December 2026

Each service and app has its own repository. Two extra repositories hold shared Java code (`zorope-java-commons`) and infrastructure (`zorope-infra`).

**Consequence:** a shared security fix needs a version update in four services. Shared code therefore stays small and contains no business logic.
