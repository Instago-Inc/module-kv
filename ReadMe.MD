module/kv - V8 module

This module is a minimal placeholder for a key/value helper in the hgi-v8 runtime.
It currently exposes a single example function to demonstrate wiring and logging behavior.

Learn more at https://instago.ai.

## Technical reference

Exports:
- example(args)

Usage:
```js
const kv = require('kv@latest');

const res = kv.example({ note: 'hello' });
// res -> { ok: true, args: { note: 'hello' } }
```

Configuration:
- None. No required or optional env keys in `env.json`.

Examples:
```js
const kv = require('kv@latest');

const result = kv.example({ id: 'demo-1', value: 123 });
if (!result || !result.ok) {
  console.error('kv.example failed');
}
```
