# Tasks: KM011 Automounted Service Account Token

- [ ] 1. Add `AutomountedServiceAccountToken` (KM011) to
      `engine/kubemend_engine/rules/security.py`: check + apply_fix
- [ ] 2. Register KM011 in the rule registry
- [ ] 3. Add violating and compliant fixtures under `tests/fixtures/`
- [ ] 4. Add detection and fix tests; run the full test suite
- [ ] 5. Add KM011 to the README rule table
- [ ] 6. Run `kubemend scan` on the violating fixture and confirm the
      finding and the generated patch look right
