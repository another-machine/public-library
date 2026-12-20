# Stegassette — STGC Format Reference

`Stegassette` implements the **STGC steganography format**: a self-describing, paired-pixel scheme built on four orthogonal transform axes. Each axis is chosen independently, persisted in a border-pixel alpha channel header, and recovered automatically on decode — no separate sidecar file required.

---

## The four axes

| Axis | Default | Description |
|------|---------|-------------|
| **traversal** | `raster` | Order in which data pixels are visited |
| **keymap** | `adjacent` | How each data pixel finds its paired key pixel |
| **combine** | `xor` | How the payload byte is mixed with the key pixel channel value |
| **channel plan** | packed r→g→b | Which RGB channels carry which bytes, and at what density |

A cover image encodes against itself (self-keying): `decode(img, img)`. The cover is also its own key, so nothing extra is stored.

---

## Combine ops

All 11 combine ops operate per-channel on unsigned 8-bit values (mod 256).

| Name | Lossless | Decode formula | Notes |
|------|----------|---------------|-------|
| `xor` | ✓ | `e ^ k` | Default; cheap, balanced bit scatter |
| `additive` | ✓ | `(e - k + 256) % 256` | Additive shift |
| `subtractive` | ✓ | `(k - e + 256) % 256` | Subtractive shift |
| `bitshift` | ✓ | `((e << 4) \| (e >> 4)) ^ k` | Nibble-swap before XOR |
| `signed` | ✓ | `((e - k + 384) % 256) - 128` | Signed additive |
| `echo` | ✓ | `e ^ (k >> 1)` | Half-shifted XOR; also modifies key pixel |
| `veil` | ✓ | `(e + k * 2) % 256` | Key-weighted addition; also modifies key |
| `whisper` | ✓ | `(e - k * 2 + 512) % 256` | Key-weighted subtraction; also modifies key |
| `midpoint` | ✗ | `(e * 2 - k + 256) % 256` | Artistic; key pixel is shifted to midpoint |
| `difference` | ✗ | `(e - k + 256) % 256` | Artistic; key drifts on encode |
| `noise` | ✗ | `(e ^ (k * 31 + 7)) % 256` | Artistic; pseudo-random scatter |

"Lossless" means the decode formula is an exact inverse of encode — `COMBINE(ENCODE_OP(a, k), k) === a` for all `a`, `k`. Artistic ops produce visually interesting results but cannot guarantee byte-exact payload recovery and should only be used for demonstration or exploration.

`echo`, `veil`, and `whisper` also apply `KEY_MOD` — the key pixel's channel value is mutated during encode to reflect the pair relationship. This makes them sensitive to key pixel ordering.

`reconstructCover` gets the cover back from the encoded image. Key-preserving ops leave it in the key pixels, exactly, at half resolution. `difference` leaves each pair's circular midpoint, which is the pair's average or 128 away from it (when the key was darker than the data pixel); `unwrapDifference` decides that bit from smoothness, as 2D phase unwrapping does. Pairs then come back as their averages: close to the cover for local keymaps (`adjacent`), and a mirrored blend for `poles` and the mirrors, because a pixel and its distant twin are all the encode keeps. `echo` restores its key pixels exactly and interpolates the rest; `noise` is interpolated.

---

## Keymaps

Each data pixel `(dx, dy)` in interior-local coordinates finds its key pixel via:

| Name | Key pixel location | Notes |
|------|--------------------|-------|
| `adjacent` | Same row: `dx-1` if row is even, `dx+1` if odd | Always a direct neighbor; never wraps |
| `poles` | `(IW-1-dx, IH-1-dy)` | Diagonally opposite corner |
| `mirror-x` | `(IW-1-dx, dy)` | Horizontal mirror |
| `mirror-y` | `(dx, IH-1-dy)` | Vertical mirror |
| `rotate` | `(IH-1-dy, dx)` (rotated 90°) | Rotation mapping |
| `offset` | `(dx + kx, dy + ky)` mod interior size | Parameterized; `kx` and `ky` stored in header |

All keymap targets are snapped to the nearest key pixel if they accidentally land on a data pixel.

---

## Traversals

Traversals determine the order data pixels are written/read. All return a `Uint32Array` of linear indices `v = y * W + x` (full-canvas coordinates).

| Name | Pattern | Params |
|------|---------|--------|
| `raster` | Left-to-right, top-to-bottom | — |
| `boustrophedon` | Snake (alternates direction each row) | — |
| `spiral` | Outside-in spiral | `rotation`: `cw` (default) or `ccw`; only `ccw` is stored |
| `radial` | Expanding ellipse from center, normalized to the canvas | `direction`: `out` (default) or `in` — which end of the ellipse the payload starts from, not which pixels it covers; always stored |
| `center-out` | Expanding circle from center, in pixels | — |
| `polar` | Angular sweep from center | — |
| `bayer` | Bayer matrix order (dispersed) | — |
| `hilbert` | Hilbert space-filling curve | — |
| `angle` | Diagonal lines at slope `a/b` | `a`, `b` (integers, stored in header) |
| `fisher-yates` | Pseudorandom permutation | `seed` (32-bit uint, stored in header) |

`fisher-yates` with a random seed is the closest Stegassette has to encryption — payloads look random without the seed. The seed is stored in the header, so an attacker who can read the header can still recover the ordering.

`radial` and `center-out` are the same idea measured two ways. `center-out` uses pixel distance, so its expanding front is a circle whatever the canvas shape — on a 16:9 image it reaches the top and bottom edges while the sides are still untouched. `radial` measures in half-widths and half-heights, so its front is the ellipse inscribed in the canvas and every edge arrives together. `center-out` is kept as it is forever: images encoded with it decode by reproducing that exact order.

---

## Canvas sizing (`fit`)

`fit` is an encode-time option and is deliberately absent from the header — the decoder reads the dimensions off the image, so how they were chosen never has to travel with it.

| Mode | Canvas |
|------|--------|
| `compact` (default) | The smallest canvas that holds the payload. The payload fills the interior to the corners. |
| `circle` | Enlarged so the payload occupies the inscribed circle/ellipse instead — about 4/π the area. |

`circle` keeps the requested aspect ratio, so it only draws a literal circle on a 1:1 canvas; landscape gets a horizontal ellipse, portrait a vertical one. It is meant to be paired with `radial`:

```typescript
Stegassette.encode({
  source: image,
  entries,
  traversal: "radial",
  params: { direction: "out" },
  fit: "circle",
});
```

Other traversals are not prohibited from using it; they simply receive a larger canvas and will not produce an elliptical footprint.

`direction` does not change that footprint. Under `fit: "circle"` both directions fill the same oval — `out` writes it center-first, `in` writes it boundary-first — so the two differ only in the order the payload is laid down and read back, which is what a reveal animation follows. Reversing the whole path instead would start the payload in the corners and leave an elliptical hole, which is the opposite of what the canvas was sized for. The pixels outside the ellipse are the corners, and they come last in both directions.

The canvas is also shrunk back to the tightest ellipse that still holds the payload. Spare capacity is invisible under a compact fit, but under a circle fit it is the gap between the payload and the ellipse it was sized for: an unwritten ring at the rim going outward, a hole at the center coming inward. The floor is a whole row or column of the grid, so on very small canvases a little spare remains.

---

## Channel plans

A channel plan controls how many bytes are extracted per pixel and via which color channels.

| Mode | Bytes per pixel | Description |
|------|----------------|-------------|
| `packed` | 3 | R, G, B each carry one independent byte (default) |
| `aligned` | 1 | One byte per pixel (stored in one chosen channel; R by default) |
| `mono` | 1 | One byte broadcast to R = G = B |

Custom plans can mix per-channel combine ops:

```
ch=r.additive+g.xor+b.subtractive
```

When the plan is the default (packed, r→g→b, one shared combine), no `ch` field appears in the header.

---

## Alpha-channel header

The STGC header is hidden in the **alpha channel of border pixels** — never in the interior RGB — so it survives pre-multiplied-alpha pipelines and is invisible to casual inspection (alpha is typically rendered as fully-opaque).

### Layout

```
[MAGIC: 4B]  [VERSION: 1B]  [B_LO: 1B]  [B_HI: 1B]  [DESC_LEN: 2B LE]
[INTERIOR_BYTES: 4B LE]  [ENTRY_COUNT: 1B]  [PAD: 1B]  [CHECKSUM: 1B XOR]
[DESCRIPTOR: desc_len bytes]  [NUL: 1B]
```

- **MAGIC** = `53 54 47 43` ("STGC" in ASCII)
- **VERSION** = `01`
- **B_LO / B_HI** = border width as two separate bytes so neither is zero (zero is clamped to 1 in PNG alpha)
- **CHECKSUM** = XOR of all preceding bytes in the fixed header (bytes 0–10); used to recover up to two zero-clamped bytes in the variable descriptor
- **DESCRIPTOR** = newline-separated `key=value` pairs (SOH `\x01` as separator): `combine`, `keymap`, `traversal`, and optional `seed`/`a`/`b`/`kx`/`ky`/`ch`/`pad`/`pack`

### Zero-clamping recovery

PNG alpha stores `0` as transparent and some renderers pre-multiply RGBA, crushing non-opaque alpha to zero. The decoder performs brute-force zero recovery: if the checksum fails, it tries all combinations of zero-clamped bytes (up to 2^20 candidates) until the XOR checksum matches.

---

## Entry table

The interior byte stream begins with a compact entry table followed by padding (if any) and the concatenated payloads:

```
[TABLE][PAD][PAYLOAD_0][PAYLOAD_1]...
```

Each table record:

```
[MIME_LEN: 2B LE]  [MIMETYPE: mime_len bytes]
[NAME_LEN: 2B LE]  [NAME: name_len bytes]
[DATA_LEN: 4B LE]
```

Payloads are written contiguously after the table. The `dataOffset` in a `DecodedEntry` is an absolute byte offset into the stream, computed from the table records.

---

## Audio entries (RFC-2586)

Audio payloads use MIME types in RFC-2586 format:

```
audio/L16; rate=44100; channels=2
audio/L8; rate=22050; channels=1
audio/L24; rate=48000; channels=2; layout=interleaved; blockSize=512
```

- **Lxx** = unsigned offset-binary PCM at `xx` bits per sample, big-endian (MSB first so the coarsest amplitude byte lands in the most-visible R channel)
- **rate** = sample rate in Hz
- **channels** = channel count
- **layout** = `planar` (default) or `interleaved` or `block`
- **blockSize** = block size in samples (only for `block` layout)

### PCM encoding

| Bits | Bytes/sample | Encode | Decode |
|------|-------------|--------|--------|
| 8 | 1 | `round((s + 1) × 127.5)` clamped to [0, 255] | `(b − 128) / 128` |
| 16 | 2 | `round(s × 32767.5 + 32767.5)` MSB first | `(b − 32768) / 32768` |
| 24 | 3 | `round(s × 8388607.5 + 8388607.5)` MSB first | `(b − 8388608) / 8388608` |

`s` is a float in [−1, 1]. 8-bit has ~1% quantization error due to offset mismatch between encode and decode.

---

## API quick reference

```typescript
import { Stegassette } from "@amplib/steganography";

// Build an audio entry
const entry = Stegassette.buildAudioEntry({
  channels: [Float32Array, Float32Array],  // per-channel PCM
  sampleRate: 44100,
  bitsPerSample: 16,  // 8 | 16 | 24
  name: "track.pcm",  // optional
});

// Encode into an image (browser)
const canvas = Stegassette.encode({
  source,         // HTMLImageElement | HTMLCanvasElement
  entries: [entry],
  combine: "xor",         // default
  keymap: "adjacent",     // default
  traversal: "raster",    // default
  border: 1,
});

// Decode (browser) — self-keying, no separate key image needed
const { entries, opts } = Stegassette.decode({ source: canvas });

// A file someone dropped or loaded: read its exact bytes first. readImg
// ignores any color profile, so files from Node, the app, and browsers all
// read the same; drawing an <img> into a canvas would convert a tagged one.
const img = await Stegassette.readImg(fileOrImageElement);
const decoded = Stegassette.decode({ source: img });

// Parse audio back out
const { channels, sampleRate } = Stegassette.parseAudioEntry(entries[0]);

// Encode/decode in Node (separate entry point)
import { Stegassette, readPng, writePng } from "@amplib/steganography/node";
const img = await readPng("input.png");
const out = Stegassette.encodeImageData({ source: img, entries });
await writePng("output.png", out);
const { entries: decoded } = Stegassette.decodeImageData({ source: out });
```
