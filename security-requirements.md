# Security Requirements

| Risk | Requirement |
| --- | --- |
| Repeated password guesses | Rate-limit failed sign-in attempts. |
| Access to another student's records | Check ownership and role on the server before returning a record. |
| Exposure of stored passwords | Store passwords using a salted password-hashing algorithm such as Argon2id. |
