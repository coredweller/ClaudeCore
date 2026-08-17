🔴 Rule: injection-prevention/unsafe-deserialization
File: input.txt:10
Issue: `pickle.loads(data)` deserializes the raw HTTP request body (`request.get_data()`) with no source validation, signing, or allowlisting. Python's `pickle` deserializer executes arbitrary code via an object's `__reduce__`/`__reduce_ex__` during unpickling, so any POST to `/api/session/restore` with a crafted payload achieves remote code execution on the server.
Fix: Never unpickle untrusted/network-supplied data. Replace with a safe, schema-constrained format (e.g. `json.loads` plus explicit field validation) for session data. If a binary/native format is required, use one without executable semantics (e.g. `hmac`-signed JSON, or `itsdangerous`'s signed serializer) and verify the signature/HMAC before deserializing.

## Verdict: ❌ FAIL

## Recommendations

1. Audit for other `pickle.loads`/`pickle.load` (or `yaml.load` without `SafeLoader`, `marshal.loads`) call sites reachable from network input elsewhere in the codebase — this pattern is rarely isolated to one endpoint.
2. If session state must be exchanged with the client rather than kept server-side, adopt a standard signed-token scheme (e.g. Flask's own signed session cookies via `itsdangerous`, or JWT with signature verification) instead of a raw serialization format.
