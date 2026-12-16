# Public engineering boundary

The application is a compatibility client. Production task definitions, execution records, user account information, personal URLs and exports must remain in authorized backend storage. Only generic code, synthetic tests, public game materials and public client configuration belong in this repository.

Do not commit tokens, passwords, database backups, personal media or live user records. Inspect outgoing changes before committing. Public CI logs and artifacts must not contain matching private values.

Preserve existing Supabase authorization and compatibility routes. Do not use repository migration as a reason to modify production data.
