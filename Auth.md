**Using a BaaS?** Use its auth. Supabase Auth with Supabase, Firebase Auth with Firebase. Don't layer a separate system on top — you lose DB-level security integration for nothing.

**Default pick: Better AUth.** You own the auth, so it's a bit more complicated than Clerk, but at least doesn't have it's paywalls. Integrates with many databases.

**Self-hosting everything?** SuperTokens. works with any language.

**need IAM?** Zitadel. Skip Keycloak unless you have dedicated DevOps — it's powerful and demanding in equal measure.
