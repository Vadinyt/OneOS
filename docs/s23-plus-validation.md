# Galaxy S23+ integration status

This branch recognises the existing OneOS Android profile `s-plus-8550` for the SM-S916 family and the separate OneiOS host row `galaxy-s23-plus`. It is a source-only diagnostic integration, not an installable release.

- Device identity is recognised without marking the S23+ as hardware-tested.
- The model gate blocks every switch acknowledgement combination.
- The shell preflight also refuses S23+ model/codename before stage checks or system changes.
- Android takeover remains unavailable on this profile.
- Existing upstream download URLs remain unchanged; no experimental runtime/APK is published.

Hardware-specific GPU, thermal and return behavior are still unverified. Compile and execute offline unit tests before marking the integration validated. Never treat model recognition as evidence of safe boot.
