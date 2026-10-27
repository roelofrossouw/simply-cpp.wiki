# Passkeys

A passkey is a key pair an authenticator (the phone, the laptop's fingerprint reader, a security
key) makes for one site: the site keeps the public key, and the user signs in by the authenticator
signing a challenge. Nothing secret is sent or kept, and a passkey only works on the site it was
made for, so it can't be phished. [sc-passkey](Reference-sc-passkey) is the site's side (the
*relying party*, WebAuthn Level 3): the options the browser needs, and every check of what it
answers. In PHP it's `SC\Passkey` ([PHP](PHP)); in the browser, `sc-passkey.js`.

## The flow

A passkey is registered once (say, from the account's security page), then used at each sign-in.
Both are a round trip: the server makes options with a fresh challenge and keeps the challenge,
the browser asks the authenticator, and the server checks the answer against the challenge.

```php
$pk = new SC\Passkey('example.com', 'Example', ['https://*.example.com']);

// 1. Registration: options for the browser, the challenge kept (Redis, the session).
$options = $pk->registrationOptions($userId, $login, $name, $idsOfTheirPasskeys);
$redis->setex("passkey:$sessionId", 300, $options['challenge']);
echo json_encode($options);
```

```js
// The page (sc-passkey.js: /usr/share/simply-cpp-passkey/sc-passkey.js, copy it to your scripts)
const options = await (await fetch('/passkey/options')).json();
const answer = await scPasskey.create(options);     // the authenticator asks the user
await fetch('/passkey/register', {method: 'POST', body: JSON.stringify(answer)});
```

```php
// 2. The answer checked; what to keep.
$made = $pk->verifyRegistration(file_get_contents('php://input'), $redis->getDel("passkey:$sessionId"));
// $made: id, publicKey (COSE, base64url), algorithm, signCount, aaguid, transports, backedUp, ...

// 3. Sign-in: options with the user's passkeys, the challenge kept again.
$options = $pk->authenticationOptions(array_map(fn($p) => ['id' => $p['id'], 'transports' => $p['transports']], $theirs));

// 4. The answer (scPasskey.get(options) in the page) checked against the kept key and count.
$id = SC\Passkey::credentialId($answer);           // which of their passkeys
$used = $pk->verifyAuthentication($answer, $challenge, $stored['publicKey'], $stored['signCount']);
// keep $used['signCount']; the user is signed in
```

Every check that fails throws `SC\PasskeyException`, `getReason()` saying which: `origin`,
`challenge`, `signature`, `counter` (the sign count went back: the authenticator may have been
cloned), `user_presence`, ... A challenge is good for one answer: delete it when it's used.

## What's decided for you

- **Origins**: exact (`https://www.example.com`) or a wildcard (`https://*.example.com`, any
  subdomain depth, not the bare domain), each the RP ID or under it. A passkey made on one
  subdomain works on the others, because it belongs to the RP ID.
- **Algorithms**: ES256, EdDSA (Ed25519) and RS256, which every authenticator in use has.
- **Attestation** is "none": the site doesn't ask which make of authenticator it is (and
  doesn't check what one says); the AAGUID is returned for showing ("iCloud Keychain").
- **User verification** is "preferred": a PIN or fingerprint when the authenticator has one.
  `requireUserVerification: true` refuses answers without it.
- **Synced passkeys** (iCloud, Google) send a sign count of 0 each time, which is fine; one that
  counts and goes back is refused.
- Cross-origin frames are refused (`crossOrigin`, `topOrigin`).

## Storing them

One row per passkey: the user, the id, the public key and algorithm as `verifyRegistration()`
gave them, the sign count (updated at each sign-in), the AAGUID, a name the user gives it,
`backedUp`, and when it was made and last used. A user may have several; pass their ids as
`exclude` when registering (so the same authenticator isn't registered twice) and as `allow`
when signing in.
