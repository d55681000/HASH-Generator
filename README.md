# Hashing and Encoding Utility

## 1. Input and Preprocessing

### Text Input
- Direct text entry.
- The text field responds to `input` and `change` events.
- When available, `requestIdleCallback` schedules input updates with a `250 ms` timeout to limit delays during continuous redraws.
- A `change` event with unchanged text does not restart the calculation.
- Text changes made without an `input` or `change` event are detected at save time.
- Text is encoded as UTF-8 before hashing or encoding.
- Grapheme-count reporting with a Unicode code-point fallback.
- Shannon entropy reporting in `bit/byte` before salt is applied.
- IME composition handling.
- Paste handling with optional sanitization.
- Editing the text field clears an active file-input state.
- An unchanged file description retains the active file input.

### Empty Text
- Empty text is accepted with a non-empty salt, an enabled HMAC key, or the empty-string test vector.
- Base64 Encode and Base85 Encode use zero input bytes under the same conditions.
- The same input rules apply when an encoder is re-enabled or the Base85 variant is changed.
- Otherwise, empty text leaves the results in `入力待ち`.

### File Input
- File picker.
- Drag-and-drop file loading.
- The first file is loaded when multiple files are dropped.
- The same file can be selected again.
- File data is processed as the original byte sequence.
- Text normalization and text sanitization do not apply to file data.
- File-mode hashing always uses one iteration.
- Base64 Decode and Base85 Decode are not supported directly on loaded file input.

### Salt and HMAC Key Input
- Both fields respond to `input` and `change` events.
- `Enter` applies the current value when no IME composition is in progress.
- Changing or clearing an enabled field invalidates results calculated with the previous value.
- Repeated events with unchanged values do not restart the calculation.
- Changes made without an `input` or `change` event are detected at save time.

### Unicode Normalization
Available modes:
- `None` (default)
- `NFC`
- `NFKC`

### Invisible-Character and Line-Ending Sanitization
Optional preprocessing removes:
- `U+200B` ZERO WIDTH SPACE
- `U+200C` ZERO WIDTH NON-JOINER
- `U+200D` ZERO WIDTH JOINER
- `U+2060` WORD JOINER
- `U+FEFF` ZERO WIDTH NO-BREAK SPACE / BOM

Line endings are normalized as follows:
- `CRLF` → `LF`
- `CR` → `LF`

### Preprocessing Order
- Sanitization is disabled by default.
- Hashing, Base64 Encode, and Base85 Encode use the text after sanitization and normalization.
- Base64 Decode and Base85 Decode use the text after sanitization and before Unicode normalization.

### Output Hexadecimal Case
- `lowercase` (default)
- `UPPERCASE`
- Hexadecimal case conversion applies to hexadecimal results and the hexadecimal fields in the btoa ASCII85 trailer.
- Base64 and Base85 alphabets are unchanged.
- The case control is hidden while the output conversion options are open or a conversion is enabled.

### Display Grouping
Available grouping presets:
- No grouping (default)
- 2 characters
- 4 characters
- 6 characters
- 8 characters
- 10 characters
- 12 characters
- 14 characters
- 16 characters
- 32 characters
- 64 characters

### Manual Grouping
- Minimum: `0`
- Maximum: `65535`
- Increment control
- Decrement control
- Direct numeric entry
- A value of `0` disables grouping.

### Custom Separator
- Any text string may be used as the grouping separator.
- The separator is initially empty.
- Selecting a grouping preset or manual grouping inserts a single space if the separator is empty.
- A custom separator is retained when switching grouping sizes.
- The separator can be cleared manually.
- Selecting no grouping clears the separator.
- Grouping is presentation-only and does not alter the stored raw result.
- Decoded text containing spaces, control characters, or non-ASCII characters is displayed without grouping.

### Start and End Characters
- A common string can be applied to both ends of the result.
- Separate start and end strings can be configured independently.
- Empty strings and multi-character strings are supported.
- The default start and end strings are empty.
- Start and end characters apply to the display only.

### Base85 Display Formatting
- Adobe ASCII85 grouping is applied inside `<~` and `~>`.
- Adobe ASCII85 start and end characters are applied outside the delimiters.
- btoa ASCII85 grouping is applied separately to each encoded line.
- btoa ASCII85 start and end characters are applied to the entire encoded payload, excluding the header and trailer.

---

## 2. Hash and Checksum Algorithms

Supported algorithms:
- CRC32 (`8` hexadecimal characters)
- CRC64 (`16` hexadecimal characters)
- MD5 (`32` hexadecimal characters)
- SHA-1 (`40` hexadecimal characters)
- SHA-224 (`56` hexadecimal characters)
- SHA-256 (`64` hexadecimal characters)
- SHA-384 (`96` hexadecimal characters)
- SHA-512 (`128` hexadecimal characters)

### CRC64 Variants
The CRC64 result can be switched between:
1. `XZ (ECMA, Reflected)` (default)
2. `WE (ECMA, Non-Reflected)`
3. `ISO (HDLC, Non-Reflected)`
4. `GO-ISO (ISO, Reflected)`
5. `Redis (Jones, Reflected)`

All five CRC64 variants are calculated and cached together.

### Web Cryptography API
- Native SHA-1, SHA-256, SHA-384, and SHA-512 operations are supported.
- JavaScript implementations are available when native operations are unavailable or fail.
- SHA-384 and SHA-512 remain available without `window.crypto.subtle`.
- A restricted-operation warning is displayed when the API is unavailable.
- API availability is recorded in the session report.

---

## 3. Salt

- Optional UTF-8 salt input.
- Salt is disabled by default.
- Salt is available for text hashing and file hashing.
- Disabling the Salt option clears the configured salt.
- Salt is not applied to Base64 or Base85 input.
- The configured salt is included in the session report when enabled.

### Salt Application
- Standard (Raw): appended at each iteration.
- Hex Handoff (Hex): appended at each iteration.
- XOR Overlay (XOR): appended at the first iteration only.
- File input: appended once after the last file byte.

---

## 4. HMAC

- Optional UTF-8 HMAC key input.
- HMAC is disabled by default.

HMAC is supported for:
- HMAC-MD5
- HMAC-SHA1
- HMAC-SHA224
- HMAC-SHA256
- HMAC-SHA384
- HMAC-SHA512

HMAC is not applied to:
- CRC32
- CRC64
- Base64
- Base85

### HMAC Settings
- HMAC is supported for text input, file input, and iterative hashing.
- An empty key is supported when HMAC is enabled.
- The corresponding hash labels change to HMAC labels when enabled.
- Disabling the HMAC option clears the configured HMAC key.
- The configured HMAC key is included in the session report when enabled.

---

## 5. Iterative Hashing

### Iteration Count
- Default: `1`
- Minimum: `1`
- Maximum UI value: `4294967295`
- Increment control
- Decrement control
- Direct numeric entry

Loaded files are processed with a fixed iteration count of `1`.

### Iteration Modes
1. `Hex Handoff (Hex)` (default)
2. `Standard (Raw)`
3. `XOR Overlay (XOR)`

### Hex Handoff (Hex)
- Subsequent input: UTF-8 encoded lowercase hexadecimal digest.
- Display case, grouping, and start and end characters are excluded.

### Standard (Raw)
- Subsequent input: binary digest.

### XOR Overlay (XOR)
- Subsequent input: binary digest.
- Output: cumulative XOR of the digest values.
- Salt is applied on the first iteration.
- CRC64 applies the same XOR accumulation independently to each CRC64 variant.

### Pause, Resume, and Cancellation
- Pause an individual hash calculation.
- Resume an individual hash calculation.
- Abort an individual hash calculation.
- Pause, resume, or abort all active hash calculations.
- Progress and iteration counts are reported separately for each algorithm.

### Iteration History
- Up to `65535` recent iterations are retained per algorithm.
- A higher target can continue from a completed iteration.
- A lower target can restore a retained result.
- Targets outside the retained history are recalculated when necessary.

---

## 6. Base64

### Encoding
- Base64 Encode is disabled by default.
- Standard RFC 4648 Base64 alphabet:
  `A-Z a-z 0-9 + /`
- Standard `=` padding is generated.
- Text input is UTF-8 encoded before Base64 encoding.
- File input can be Base64 encoded.
- Large-file Base64 output supports streaming.

### Decoding
- Base64 Decode is disabled by default.
- Available validation modes: `Lenient` (default) and `Strict`.

#### Lenient Validation
- Removes whitespace.
- Accepts standard Base64 characters.
- Accepts URL-safe `-` and `_`.
- Converts:
  - `-` → `+`
  - `_` → `/`
- Automatically adds missing `=` padding until the encoded length is a multiple of 4.
- Rejects invalid characters.
- Rejects misplaced or excessive padding.
- Rejects unpadded lengths with a remainder of `1` when divided by `4`.

#### Strict Validation
Strict mode accepts standard RFC 4648 Base64 only.

Validation includes:
- Whitespace is prohibited.
- URL-safe `-` and `_` are prohibited.
- Only `A-Z`, `a-z`, `0-9`, `+`, `/`, and `=` are accepted.
- Encoded length must be an exact multiple of 4.
- Padding is limited to zero, one, or two trailing `=` characters.
- Padding placement is validated.
- Non-zero pad bits are rejected.

### Decoded Output
Decoded data can be returned as:
- UTF-8 text
- Binary data

When automatic file detection is disabled, decoded bytes are converted to UTF-8 text. Invalid sequences are replaced with `U+FFFD`.

When automatic file detection is enabled:
- UTF-8 text that passes the control-character check is returned as text.
- Data identified as binary is retained as bytes and can be downloaded with a detected extension and MIME type.

The original decoded bytes are retained for output conversion.

### Text-Encoding Limit
For text input:
- Base64 Encode input limit: `50,000,000` bytes.

---

## 7. Base85

### Supported Variants
1. `Standard ASCII85` (default)
2. `Adobe ASCII85`
3. `btoa ASCII85`
4. `ZeroMQ (Z85)`
5. `RFC 1924 Alphabet (Block)`

- Base85 Encode and Base85 Decode are disabled by default.
- The active variant can be cycled from the Base85 format control or either Base85 result label.

### Standard ASCII85
- Character range corresponds to ASCII characters `!` through `u`.
- Supports `z` shorthand for a four-byte all-zero block.
- Rejects `y` shorthand.
- Supports partial final input blocks.

### Adobe ASCII85
- Uses the same base alphabet as Standard ASCII85.
- Encoded output is wrapped with:
  - Prefix: `<~`
  - Suffix: `~>`
- Encoded empty input: `<~~>`
- Decoder accepts wrapped or unwrapped input.
- Supports `z`.
- Rejects `y` shorthand.
- Supports partial final input blocks.

### btoa ASCII85
- Header: `xbtoa Begin`
- Encoded line length: up to `78` characters.
- Trailer: `xbtoa End N <decimal-length> <hexadecimal-length> E <hex> S <hex> R <hex>`
- The empty-input trailer is `xbtoa End N 0 0 E 0 S 0 R 0`.
- Supports `z` shorthand for a four-byte all-zero block.
- Supports `y` shorthand for four ASCII space bytes.
- Partial final input blocks are padded with zero bytes.
- Framed input is checked for length, padding, and all three checksum fields.
- Unframed input is accepted in complete blocks.

### ZeroMQ (Z85)
- Uses the Z85 alphabet.
- Encoding input length must be a multiple of 4 bytes.
- Decoding input length must be a multiple of 5 characters.

### RFC 1924 Alphabet (Block)
- Uses the RFC 1924 Base85 alphabet.
- Each 4-byte block is encoded as 5 characters.
- Encoding input length must be a multiple of 4 bytes.
- Decoding input length must be a multiple of 5 characters.

### Base85 Decode Validation
- Whitespace is ignored in the encoded payload.
- Characters are validated against the selected Base85 alphabet.
- ASCII85 shorthand is accepted only at block boundaries.
- Standard ASCII85 and Adobe ASCII85 accept final blocks of 2, 3, or 4 encoded digits.
- A single trailing ASCII85 digit is invalid.
- ZeroMQ Z85 and RFC 1924 Alphabet (Block) require exact 5-character encoded blocks.
- Values exceeding the unsigned 32-bit range are rejected.

### Base85 Variant Detection
- Adobe ASCII85 framing: `<~ ... ~>`
- btoa ASCII85 framing: `xbtoa Begin` / `xbtoa End`
- Candidate matching is supported for all five variants.
- Multiple matching candidates can be reported.

### Decoded Output
- UTF-8 text
- Binary data with automatic file detection enabled
- Original decoded bytes for output conversion

### Text-Encoding Limit
For text input:
- Base85 Encode input limit: `50,000,000` bytes.

---

## 8. Automatic File-Type Detection for Decoded Base Data

Automatic file detection can be enabled for:
- Base64 Decode
- Base85 Decode

### Text and Binary Data
- Automatic file detection is disabled by default.
- With detection disabled, decoded data is returned as UTF-8 text.
- With detection enabled, invalid UTF-8 sequences are treated as binary data.
- Control bytes `0x00` through `0x1F` in the first `512` bytes also indicate binary data, except for `TAB`, `LF`, and `CR`.
- All other valid UTF-8 data is returned as text.

### Signature Detection
- Minimum binary data size for detection: `16` bytes.
- Initial signature scan: up to `512` bytes.
- ISO 9660 identifier: `CD001` at byte offset `32769`.

Binary data shorter than `16` bytes and unrecognized binary data use:
- Extension: `.bin`
- MIME type: `application/octet-stream`

---

## 9. Recognized Binary Output Types

### Images

| Extension | MIME Type | Detection |
|---|---|---|
| `.png` | `image/png` | PNG signature |
| `.jpg` | `image/jpeg` | JPEG signature |
| `.gif` | `image/gif` | GIF signature |
| `.bmp` | `image/bmp` | BMP signature |
| `.tif` | `image/tiff` | Little-endian TIFF signature |
| `.tif` | `image/tiff` | Big-endian TIFF signature |
| `.ico` | `image/x-icon` | ICO signature |
| `.cur` | `image/x-icon` | CUR signature |
| `.jp2` | `image/jp2` | JPEG 2000 signature |
| `.psd` | `image/vnd.adobe.photoshop` | Photoshop signature |
| `.dds` | `image/vnd.ms-dds` | DDS signature |
| `.exr` | `image/x-exr` | OpenEXR signature |
| `.webp` | `image/webp` | RIFF/WEBP container |
| `.heic` | `image/heic` | BMFF brands `heic`, `heix`, `mif1` |
| `.avif` | `image/avif` | BMFF brands `avif`, `avis` |
| `.svg` | `image/svg+xml` | XML/SVG text signature |

### Audio

| Extension | MIME Type | Detection |
|---|---|---|
| `.mp3` | `audio/mpeg` | ID3 / MPEG audio frame signatures |
| `.aac` | `audio/aac` | AAC frame signatures |
| `.ogg` | `audio/ogg` | Ogg signature |
| `.flac` | `audio/flac` | FLAC signature |
| `.mid` | `audio/midi` | MIDI signature |
| `.dsf` | `audio/x-dsf` | DSF signature |
| `.dff` | `audio/x-dff` | DSDIFF container |
| `.tta` | `audio/x-tta` | TTA signature |
| `.ape` | `audio/ape` | Monkey's Audio signature |
| `.wv` | `audio/wavpack` | WavPack signature |
| `.wma` | `audio/x-ms-wma` | ASF/WMA signature |
| `.wav` | `audio/wav` | RIFF/WAVE container |
| `.aiff` | `audio/x-aiff` | AIFF / AIFC container |
| `.m4a` | `audio/mp4` | BMFF brand `M4A` |

### Video

| Extension | MIME Type | Detection |
|---|---|---|
| `.mkv` | `video/x-matroska` | EBML / Matroska signature |
| `.webm` | `video/webm` | EBML signature with WebM identifier |
| `.mpg` | `video/mpeg` | MPEG program/video signatures |
| `.mp4` | `video/mp4` | BMFF brands `mp41`, `mp42`, `isom`; unknown `ftyp` defaults to MP4 |
| `.m4v` | `video/mp4` | BMFF brand `M4V` |
| `.mov` | `video/quicktime` | BMFF brand `qt` |
| `.avi` | `video/x-msvideo` | RIFF/AVI container |

### Archives

| Extension | MIME Type |
|---|---|
| `.zip` | `application/zip` |
| `.rar` | `application/x-rar-compressed` |
| `.7z` | `application/x-7z-compressed` |
| `.gz` | `application/gzip` |
| `.bz2` | `application/x-bzip2` |
| `.tar` | `application/x-tar` |

### Documents, Executables, Disk Images, and Other Types

| Extension | MIME Type |
|---|---|
| `.pdf` | `application/pdf` |
| `.iso` | `application/x-iso9660-image` |
| `.exe` | `application/x-msdownload` |
| `.cab` | `application/vnd.ms-cab-compressed` |
| `.msi` | `application/x-msi` |
| `.lnk` | `application/x-ms-shortcut` |
| `.chm` | `application/vnd.ms-htmlhelp` |
| `.vhdx` | `application/x-vhd` |
| `.dwg` | `image/vnd.dwg` |
| `.blend` | `application/x-blender` |
| `.txt` | `text/plain; charset=utf-16le` |
| `.txt` | `text/plain; charset=utf-16be` |
| `.bin` | `application/octet-stream` |

---

## 10. File-Structure Analysis

- Structural inspection is performed during normal file loading.
- Files smaller than `16` bytes are classified as unknown.
- Read errors are reported separately.
- Files above `300 MiB` bypass the initial structural inspection.

Recognized structural classifications include:
- Windows PE executable (`EXE` / `DLL`)
- MS-DOS executable
- Unverified PE-style executable
- MP3 with ID3v2 metadata and estimated tag size
- SQLite 3 database
- ZIP archive
- ZIP or ZIP64 archive with a verified tail (`ZIP Archive（終端確認済み）`)
- JPEG image
- PNG image
- Generic binary data

### ZIP and ZIP64 Tail Verification
- Single-disk ZIP and ZIP64 archives, including empty archives
- Classic ZIP archives with up to `65535` entries
- ZIP64 archives with 64-bit entry counts, sizes, and offsets
- End of Central Directory (EOCD) signature
- End-of-file position and comment length
- ZIP64 EOCD locator, record signature, and record length
- Matching disk numbers and entry counts
- Consistency between ZIP and ZIP64 fields
- Central directory size, offset bounds, and first entry signature for non-empty archives
- Maximum ZIP comment length: `65535` bytes

### Polyglot Detection
Files with a non-ZIP header and a verified ZIP or ZIP64 tail are flagged as possible polyglot files.

### Scan Windows
- Initial structural scan: up to `8192` bytes from the file start.
- Tail structural scan: up to `65557` bytes from the file end.
- Additional reads for the PE header, central directory signature, and ZIP64 end records when required.

---

## 11. Match and Verification Mode

### Comparison Input
- Empty or whitespace-only input is rejected.
- Only enabled results with an available comparison value are checked.
- The selected copy mode determines the comparison value.
- Matching is exact and case-sensitive.
- Leading and trailing whitespace, separators, and start and end characters are preserved.
- The first matching result is reported.

### Hash Comparison
Supported:
- CRC32
- CRC64
- MD5
- SHA-1
- SHA-224
- SHA-256
- SHA-384
- SHA-512

### CRC64 Comparison
- Only the selected CRC64 variant is compared.
- The matching variant is included in the result notification.

### Base Comparison
Supported:
- Base64 Encoded output
- Base64 Decoded output
- Base85 Encoded output
- Base85 Decoded output

### Base85 Variant Inference
- Available when no direct match is found and the input contains non-hexadecimal characters.
- One or more candidate variants can be reported.

### Continuous Comparison
- Disabled by default.
- Available for iterative text hashing with Web Worker support.
- Supports all eight hash and checksum results.
- The target algorithm is identified by digest length.
- Only one target is monitored at a time.
- Uses the selected CRC64 variant, output conversion settings, and copy mode.
- The matching algorithm and iteration number are reported.
- Active hash calculations in the same session are paused on a match.
- Paused calculations can be resumed.

### Comparison Metrics
Comparison notifications can include:
- Grapheme count
- Shannon entropy of the entered UTF-8 text in `bit/byte`

---

## 12. Built-In Test Vectors

### Available Test Inputs
Selectable test vectors: `79`
- Empty string
- `abc`
- `123456789`
- `55`, `56`, `57`, `63`, `64`, and `65` byte inputs
- Japanese text
- NFC and NFKC normalization
- Supplementary Kanji
- Paired, isolated, repeated, and reversed UTF-16 surrogates
- Invisible characters and line endings
- Salt
- HMAC
- Base64 Encode
- Base64 Decode with lenient and strict validation
- Base64 invalid characters, whitespace, length, padding, and pad bits
- Base85 Encode and Decode for all five variants
- Base85 invalid characters, length, and overflow
- Hex Handoff, Standard, and XOR Overlay with `2` and `3` iterations
- Hash output conversion with Base64 and Base85
- Base64 and Base85 encoded and decoded output conversion

### Apply
- Applying a test vector clears the active file input.
- The empty-string test vector remains active across setting changes until the text is edited or another input is loaded.
- Automatic file detection is disabled.

The selected test vector supplies the input and applicable settings.
- Unicode normalization
- Invisible-character and line-ending sanitization
- Salt
- HMAC
- Iteration count
- Iteration mode
- Base64 and Base85 encoding and decoding
- Base64 validation mode
- Base85 variant
- Output conversion order and handoff mode

### Verify
Built-in verification covers:
- CRC32
- Selected CRC64 variant
- MD5
- SHA-1
- SHA-224
- SHA-256
- SHA-384
- SHA-512
- Base64 and Base85 results
- Expected validation errors
- Converted output values

Verification can report individual self-test failures.

### Automatic Verification
- Requires Web Worker support.
- All `79` selectable test vectors.
- `25` system display checks.
- `19` internal test groups.
- Planned internal checks with Web Cryptography API support: `1795`.
- Planned internal checks without Web Cryptography API support: `1747`.
- Both totals include `66` session record checks and `237` regression checks.
- The `13` FANUC checks and `12` IBM checks cover registration, cycling, restoration, CSS, colors, and the file drop animation. The expected background order and IBM glow color are defined independently of the file drop colors.
- The FANUC checks verify header colors, computed font weights, and strokes where supported. They compare the first line’s top and left insets, allowing up to one CSS pixel for rounding.
- The IBM checks verify the orange glow on labels, the main input, the heading, and results. They also cover reverse-video selection, the solid background, and the scrollbar highlight.
- Verification measures the active theme on screen. It uses a hidden sample for inactive backgrounds and for IBM glow during transitions. It also checks that the active IBM `NORMAL` display has no glow. These checks leave the selected themes and saved preferences unchanged.
- The `18` display checks cover the main input placeholder, RGB mask, red and blue text fringes, CRT timing and keyframes, and separation of display effects from background colors.
- The `12` theme checks cover the starting, peak, and ending colors of the file drop animation on all five backgrounds, animation playback and cleanup, theme order, and recovery from storage read and write failures.
- The `8` screen checks cover the main input prompt and its ancestors, the size and position of the CRT layer, the rendered RGB mask, the text shadows on the heading and results, and three animated effects.
- With `DEFAULT` selected, verification samples scanline position, opacity, and light band position over time. With `NORMAL` selected, it checks that the CRT effects are off.
- The live prompt check is skipped if the main field contains text. Motion checks are skipped if the page is hidden, the display mode changes during sampling, or the browser produces no frames for comparison.
- The integrity check covers all registered themes and checks the active FANUC or IBM appearance. Verification, integrity, and session save diagnostics use Japanese messages.
- Empty-input and default-setting checks before internal verification and at completion.
- Progress, pause, resume, and cancellation.
- Pass, failure, and skip reporting.

---

## 13. Startup Input Preset

If the main input field is empty or contains only whitespace during application initialization:
- A fixed `8 × 8` preset text matrix is inserted automatically.
- An input event is dispatched.

---

## 14. Result Presentation and Interaction

### Result Rendering
- Eight hash and checksum results.
- Four optional Base64 and Base85 results.
- Completed results are displayed as they become available.
- Iterative hash values and progress are updated independently.
- Disabling a Base64 or Base85 encoder or decoder clears its result.

Each result can maintain:
- Raw result data
- Formatted display data
- Progress status
- Binary-result metadata
- Large-text result metadata

### Overall Status for Text Input
- `計算中` while hashing is in progress or an enabled Base64 or Base85 operation is still running.
- `一時停止` when all active hash calculations are paused.
- `中止` when all hash calculations are aborted.
- `エラー` for hash, encoding, or decoding failures, including invalid Z85 input lengths.
- `完了` when processing finishes successfully.
- The status is updated when a failed operation is retried or disabled.

### Base64 and Base85 Output Conversion
- Disabled by default.
- Available for hash, checksum, Base64, and Base85 results.
- Hash and checksum input: binary digest.
- Encoded input: UTF-8 bytes of the encoded text.
- Decoded input: original decoded bytes.
- Base85 uses the currently selected variant.

#### Conversion Order
1. `Base64`
2. `Base85`
3. `Base64 → Base85`
4. `Base85 → Base64`

- Conversion order follows the order in which the options are enabled.
- `*` identifies the first enabled conversion.
- The second conversion receives the UTF-8 bytes of the first encoded result.
- For inline results, a failed conversion retains the last successful value or the original result.

#### Handoff Mode
- `Hex` (default): UTF-8 encoded lowercase hexadecimal text at each stage.
- `Raw`: input bytes at each stage.

### Copy Mode
- `Actual` (default): the final value without display formatting.
- `Display`: the displayed value with the selected case, grouping, separator, and start and end characters.

### Copy
For normal text results:
- Clicking the result copies the value selected by the current copy mode.
- `Enter` activates the focused result.
- `Space` activates the focused result.

Clipboard behavior:
- Secure context with Clipboard API: `navigator.clipboard.writeText`.
- Fallback: temporary read-only textarea and legacy copy command.

### Binary Result
Clicking an unconverted binary result downloads the original decoded bytes.

### Large Text Result
- Inline text limit: `102400` UTF-16 code units.
- Larger text results and streamed text blobs are downloaded as text files.

---

## 15. Export and Download Formats

### Session Export
- Session format: `SONY-HASH-SESSION/4`
- Snapshot state: `LIVE`, `PAUSED`, or `FINAL`
- HTML session record: `<package-name>.html`
- Markdown summary: `<package-name>.md`
- Both files use the same snapshot ID.
- Both files omit previous results from disabled Base64 and Base85 encoders and decoders.

### Snapshot Capture
- Pending input and display updates are applied before capture.
- Saved results and displayed values correspond to the same input revision.
- A `LIVE` snapshot can include completed results while other calculations are still running.
- Completed Base64 and Base85 results are checked against the captured display data.
- A change to the input, active salt, HMAC key, or iteration target during capture cancels the snapshot.
- Snapshot capture is unavailable during file-structure analysis.

### Package Name
- Default: `SONY-HASH-SESSION-YYYYMMDD-HHMMSS-NNN`
- Timestamp: Japan Standard Time with the network-time offset when available.
- Sequence: starts at `001` for each second.
- The folder name and both filenames share the same editable name.
- Leading and trailing whitespace is removed.
- Maximum length: `120` UTF-16 code units.
- Empty names, reserved device names, control characters, invalid filename characters, and trailing periods are rejected.

### HTML Session Record
- Format: `SONY-HASH-RECORD/8`
- Extension: `.html`
- MIME type: `text/html;charset=utf-8`
- Standalone HTML with embedded JSON session data.
- SHA-256 of the session data when available.
- The embedded JSON records disabled Base64 and Base85 operations as `not_run` with empty result and display fields.

The record can include:
- Snapshot ID, state, and generation timestamp
- Runtime platform and native application state
- Isolation-mode state
- Storage-isolation warning
- Web Cryptography API warning
- System information
- Network information
- Network request history and totals
- Location information
- Overall processing status
- Settings at calculation start and changes at save time
- System, display, and background themes
- Comparison input and continuous comparison state
- Character encoding
- Normalization state
- Sanitization state
- Hexadecimal case
- Grouping size
- Custom separator
- Start and end characters
- Copy mode
- Output conversion order and handoff mode
- Target iteration count
- Iteration mode
- Salt value
- HMAC key value
- CRC64 variant
- Base64 validation mode
- Base85 variant
- Automatic Base file-detection state
- Input type
- Input filename
- Input size
- Input MIME type
- Input file modification time
- Text grapheme count
- Input text content
- Original, converted, and displayed results
- CRC64 variant results
- Individual conversion stages
- Per-result progress and iteration history counts
- Automatic verification results

### Markdown Summary
- Format: `SONY-HASH-SUMMARY/6`
- Extension: `.md`
- MIME type: `text/markdown;charset=utf-8`
- Snapshot ID, state, application version, and save time
- System, device, browser, and network information
- Text input as entered
- Sanitized and normalized text when changed
- Filename, size, and MIME type for file input
- Current settings and enabled results
- Result status, iteration count, and history count
- Original value, converted value, and displayed value at save time
- Binary values in hexadecimal
- `N/A` for pending or streamed values

### Saved Input
- Text input is included in full.
- The embedded JSON retains the entered, sanitized, normalized, and displayed text separately.
- File input is represented by file metadata.
- The saved salt and HMAC key are checked against the values used for the calculation.
- Both files include the current salt and HMAC key in plain text when enabled.
- In the embedded JSON settings, an empty salt or HMAC key is stored as `""` when enabled and `null` when disabled.

### Session Save Path
- `showDirectoryPicker()` selects the parent directory when available.
- Both files are written to a subdirectory with the package name.
- An existing directory requires overwrite confirmation.
- Each file is read back and verified after writing.
- Partial write failures are reported.
- Without directory selection support, the two files are downloaded separately without read-back verification.

### Direct Large-File Base64 Output
Suggested filename:
- `base64_out.txt`

### Direct Large-File Base85 Output
Suggested filename:
- `base85_out.txt`

### Large Text Result Download
Filename pattern:
- `SONY_HASH_<result-element-id>.txt`

Examples:
- `SONY_HASH_Base64-Enc.txt`
- `SONY_HASH_Base85-Enc.txt`

MIME type:
- `text/plain`

### Binary Decoded Output
Filename pattern:
- `decoded_YYYYMMDD_HHMMSS.<detected-extension>`
- Timestamp: local system time.

MIME type:
- Determined from the detected binary file type.
- Unknown data uses `application/octet-stream`.

---

## 16. File Size and Streaming Behavior

### Small-File Threshold
A file is treated as a small file when:
- File size is `10 MiB` or less.

Small-file processing:
- Reads the entire file into memory.
- Supports CRC32.
- Supports all CRC64 variants.
- Supports MD5.
- Supports SHA-1.
- Supports SHA-224.
- Supports SHA-256.
- Supports SHA-384.
- Supports SHA-512.
- Supports all six HMAC variants.
- Supports Base64 Encode when enabled.
- Supports Base85 Encode when enabled.

### Large-File Path
For files larger than `10 MiB`:
- Requires `file.stream()` and Web Worker support.
- Uses worker-backed incremental hashing.
- Supports incremental CRC32.
- Supports incremental CRC64.
- Supports incremental MD5.
- Supports incremental SHA-1.
- Supports incremental SHA-224.
- Supports incremental SHA-256.
- Supports incremental SHA-384.
- Supports incremental SHA-512.
- Supports all six HMAC variants.
- Base64 encoding can be streamed.
- Base85 encoding can be streamed.
- Output conversion can be applied to the encoded stream.
- The number of bytes read is checked against the file size.

### Z85 / RFC 1924 Large-File Constraint
For ZeroMQ Z85 or RFC 1924 Alphabet (Block):
- Entire file size must be divisible by 4.
- Otherwise Base85 encoding is rejected before streaming output begins.

### Adobe ASCII85 Streaming
When Adobe ASCII85 is streamed:
- `<~` is written before encoded data.
- `~>` is written after encoded data.

### btoa ASCII85 Streaming
- `xbtoa Begin` is written before encoded data.
- Encoded lines are limited to `78` characters.
- The original length and the `E`, `S`, and `R` checksum fields are written in the trailer.

### Browser File-Size Limits
When `showSaveFilePicker()` is available and isolation mode is not active:
- Normal file-loading threshold: up to `300 MiB`.
- Files above `300 MiB` remain in `待機` until `巨大ファイル出力開始` is selected.
- Changing or clearing the salt or HMAC key leaves the file in `待機`.
- Session exports during standby use the salt and HMAC key values at save time.
- Replacing the file description with text before processing starts cancels the pending file output.

When direct stream-save support is unavailable:
- File input is limited to `50 MiB`.
- A rejected file leaves the previous input unchanged.

### Direct-to-Disk Output
For oversized files in a supported environment:
- A separate save destination is requested for each enabled encoder.
- Base64 and Base85 require distinct destination files.
- Files with the same name in different directories are supported.
- Selecting the same file twice prompts for a different second destination or cancellation.
- Both destinations are checked before either output stream is opened.
- Cancelling destination selection or failing to verify distinct files leaves the input in `待機`.
- Hashing without either encoder is supported.
- Base64 output can be written directly to a selected file.
- Base85 output can be written directly to a selected file.
- Output streams are closed when processing finishes.
- Pending writes are aborted on cancellation.

### In-Memory Large Encoded Output
When no direct write handle is active:
- Large Base64 encoded data is assembled into a text blob.
- Large Base85 encoded data is assembled into a text blob.
- The result can then be downloaded as a text file.

---

## 17. Worker Processing

Text hashing, Base64 and Base85 processing, and large-file streaming require Web Worker support.

Dedicated Web Workers are used for:
- Hash calculations
- Base64 operations
- Base85 operations

### Small-File Hashing
- Worker threshold: `200000` bytes including the salt.
- CRC32 is available immediately after the file is read.
- MD5 and SHA-224 are calculated locally at or below the threshold.
- CRC64 variants are calculated in a worker.
- Native SHA-1 and SHA-256 are used at or below the threshold when available.
- Native SHA-384 and SHA-512 are available throughout the small-file range.

### Worker Operations
- Iterative hashing
- Per-algorithm progress and partial results
- Iteration history and target changes
- Continuous comparison
- Pause and resume
- Incremental large-file hashing
- Incremental Base64 and Base85 output conversion
- Hash self-test verification
- Per-algorithm abort signaling
- Worker termination and recreation after failures
- Transferable `ArrayBuffer` support
- Rejection of results from previous calculations

Workers are terminated during page unload.

---

## 18. Themes and Display

### System Theme
1. `DEFAULT`
2. `NORMAL`

### Display Theme
1. `DEFAULT`
2. `NORMAL`

- `DEFAULT` applies CRT glass reflections, edge shading, scanlines, an RGB mask, a moving light band, and text glow. Highlighted text also has red and blue fringes.
- The main input placeholder uses the same muted theme color and 60% opacity as the other input hints. Only `DEFAULT` adds a soft glow to the main hint.
- The CRT scanlines, flicker, and moving light band repeat every `4`, `0.15`, and `6` seconds, respectively.
- The display derives its glass tint from the background and text colors. The highlight color and background determine the glow around results.
- Browsers without CSS `color-mix()` support use a simpler CRT effect with text-colored glow.
- `NORMAL` shows the selected background without CRT effects.

### Background Theme
1. `DEFAULT`
2. `Command`
3. `PowerShell`
4. `FANUC`
5. `IBM`

The file drop area pulses in green for `DEFAULT`, white for `Command`, yellow for `PowerShell` and `FANUC`, and orange for `IBM`.

### FANUC Background
- Dark gray gradient with warm white text and yellow highlights.
- The header spans the top of the page in yellow (`#FFD200`). The `SONY HASH` title and the `FANUC` name in the background control are red (`#BE0000`). The `背景：` label, other controls, and separators are black (`#000000`).
- The title, controls, and separators use bold lettering with a fine matching stroke where supported.
- The content area scales with the window width. The main input uses equal top and left spacing, accounting for the space above the first line of text.
- The header keeps its colors when the theme controls are collapsed or the display mode changes. Selecting another background restores its usual header colors.
- The file drop area pulses in yellow while a file is dragged over it.

### IBM Background
- Inspired by the DEC VT220 Amber and IBM 3151 terminals.
- Saturated orange text (`#FF8800`) and amber highlights (`#FFAB00`) on solid black (`#000000`).
- The `DEFAULT` display adds a soft glow to labels, a stronger glow to the main input, and the brightest glow to the title and results. The `NORMAL` display uses the same colors without glow.
- Selected text appears in reverse video. The file drop area pulses in orange.

### Theme Selection
- System, display, and background themes can be cycled independently.
- The default setting for each theme is `DEFAULT`.
- Each selection is stored separately in `localStorage`.
- At startup, the app reads the previous `sonyHash.theme` setting and all three current settings before migrating them. If any initial read fails, the app leaves the stored settings untouched.
- Migration removes `sonyHash.theme` only after reading back and confirming all three current values. A failed write or readback leaves the previous setting available for the next launch.
- Isolation mode uses in-memory settings.
- Theme changes use the View Transitions API when available.
- Theme changes are immediate when View Transitions are unavailable.

### Theme Storage Keys
- `sonyHash.visual.system`
- `sonyHash.visual.display`
- `sonyHash.visual.background`

### Fullscreen
- Enter fullscreen.
- Exit fullscreen.
- Supports standard and WebKit-prefixed fullscreen APIs.
- The control label reflects the current fullscreen state.
- The fullscreen control is disabled in the native Capacitor environment.

### Responsive Presentation
- Single-column result layout below `720` CSS pixels.
- Two-column result layout at `720` CSS pixels and above.
- Capacitor Android UI scale: `0.500`.
- System-panel spacing is recalculated when the viewport changes.

---

## 19. System and Environment Diagnostics

The system panel can report, when browser APIs permit:
- Application version (`20261231A-N/A-00-G`)
- Platform
- Operating-system version
- CPU architecture
- Platform bitness
- Browser language
- Time zone
- Date and time in Japan Standard Time
- Japanese calendar year and day of the week
- Non-Japanese locale, time zone, and country indicators
- Desktop / mobile classification
- Maximum touch-point count
- Logical processor count
- Estimated device memory
- GPU renderer
- Screen width and height
- Device pixel ratio
- Screen color depth
- HDR / SDR capability
- Viewport dimensions
- Browser brand and version
- Browser vendor fallback
- Operating-system dark / light preference
- ASCII and Japanese font verification status
- Battery percentage
- Charging state
- Connection type, public IP address, and location
- Web Cryptography API availability
- Isolation and storage status

Unavailable values can be displayed as `N/A`.

### GPU Detection
GPU information is attempted through:
1. WebGPU adapter information
2. WebGL / WebGL2 debug renderer information
3. Browser capability/status fallback

### User-Agent Client Hints
When high-entropy client hints are available, the utility requests:
- OS version
- Architecture
- Bitness
- Device model

---

## 20. Network Diagnostics

### Internet Access
1. `TIME` (default): network time only.
2. `ON`: network time, public IP, and IP-based location.
3. `OFF`: network time, public IP, and location requests disabled.

- The selected mode is reset on page reload.
- Isolation mode forces `OFF`.
- Active requests are cancelled when the mode changes.

### Connection Information
When supported by the browser Network Information API:
- Effective connection type
- Estimated downstream bandwidth in Mbps
- Estimated RTT in milliseconds

### Public IP
- Available in `ON` mode.
- Primary endpoint: `https://api.ipify.org?format=json`
- IPv4 and IPv6 are distinguished.
- Public-IP cache duration: `120000` ms.
- Public-IP requests use a `3000` ms timeout.
- Maximum response size: `16384` bytes.
- Retry intervals after lookup failure: `60`, `120`, and `300` seconds.
- Offline state is reported.
- Public-IP lookup is disabled in isolation mode.

### Network Time
- Available in `TIME` and `ON` modes.
- Endpoint: `https://worldtimeapi.org/api/timezone/Asia/Tokyo`
- Timeout: `3000` ms.
- Maximum response size: `65536` bytes.
- The calculated offset is used for displayed time and session timestamps.
- Synchronization is repeated when the page becomes visible and the last update is at least `1 hour` old.
- The offset returns to zero on failure or offline state.

### Online / Offline Events
When network connectivity changes:
- Network time is resynchronized after reconnection when permitted.
- Public IP and location information are refreshed after reconnection when permitted.
- Offline state is reflected in the system panel.

### Network Request Log
- Up to `256` recent events.
- Policy changes, transfers, failed requests, and denied requests.
- Event totals and the number of discarded entries.

---

## 21. Location Information

Location lookup is available in `ON` mode only.

### Lookup Method
- IP-based location lookup.
- Timeout per provider: `3500` ms.
- Maximum JSON response size: `131072` bytes.
- The returned IP address must match the requested IP address.

Provider fallback sequence:
1. `ipwho.is`
2. `ipapi.co`
3. `ipinfo.io`

### Public-IP Lookup Fallback
- If the primary IP lookup fails, the same providers are queried for both IP and location in the order listed above.
- Final fallback: `https://www.cloudflare.com/cdn-cgi/trace`
- Cloudflare results are limited to the public IP address and country code.
- Maximum trace response size: `65536` bytes.

### Japan-Specific Formatting
For Japanese IP results, location output can include:
- Country
- Prefecture
- Municipality / ward
- Postal code
- ISP / organization

The implementation contains:
- Japanese prefecture name mapping
- Prefecture-code mapping
- Tokyo ward mapping
- Major-city name mapping
- Japanese postal-code formatting

### Non-Japan Results
- Location label: `圏外`
- Country code and Japanese country name when available.

### Cache
- Location information can be reused for the same IP address for up to `12 hours`.

### Isolation Mode
Location lookup is disabled while zero-egress isolation mode is active.

---

## 22. Zero-Egress Stateless Isolation Mode

### Activation
Isolation mode is enabled when the page is loaded with:
- Query parameter: `?U-571=1`
- Fragment: `#U-571`

The interface can also toggle the isolation state by reloading the page with or without the activation parameter.

### Interface
- The Internet access control is hidden.
- Battery information is displayed as `N/A（ZESS）`.
- The status line shows `ZESS：稼働中 / Storage隔離：正常` when both Web Storage areas are isolated.

### Content Security Policy
The isolation-mode policy includes:
- `default-src 'none'`
- `connect-src 'none'`
- `frame-src 'none'`
- `form-action 'none'`
- `object-src 'none'`
- `base-uri 'none'`
- `script-src 'unsafe-inline' blob:`
- `style-src 'unsafe-inline'`
- `worker-src blob:`
- `img-src data:`

When serving the HTML over HTTP or HTTPS, send the following response header in both modes to prevent other pages from embedding it.

```http
Content-Security-Policy: frame-ancestors 'none'
```

Browsers ignore `frame-ancestors` in a `<meta>` policy. Opening the HTML as a local file does not supply an HTTP response header. The page’s `frame-src 'none'` directive controls which frames the page can load.

### Network Isolation
While active:
- `fetch` is replaced with a blocked implementation.
- `XMLHttpRequest` is replaced with a blocked implementation.
- Direct WebSocket, EventSource, WebTransport, WebRTC, and beacon requests are blocked where supported.
- Direct worker creation and service worker registration are restricted.
- Public-IP lookup is disabled.
- Location lookup is disabled.
- Network-time synchronization is disabled.

### Storage Isolation
- Separate in-memory replacements are used for `localStorage` and `sessionStorage` when available.
- The isolation state is checked separately for both storage mechanisms.

The session record can indicate:
- Complete storage isolation
- `localStorage` isolation failure
- `sessionStorage` isolation failure
- Combined incomplete storage isolation

### Persistent-State Cleanup
Cleanup applies to all accessible storage listed below for the current origin, including data belonging to other applications on the same origin.

Isolation initialization attempts to:
- Clear all `localStorage` entries.
- Clear all `sessionStorage` entries.
- Unregister all accessible service workers.
- Delete all Cache Storage entries.
- Delete all enumerable IndexedDB databases, including databases with empty names.

### Cleanup Status
- Asynchronous timeout per storage group: `5000` ms.
- States: `pending`, `cleared`, `unavailable`, `blocked`, `timeout`, and `error`.
- Web Storage is cleared again on isolation shutdown.

### File System Access
- Direct-to-disk Base64 and Base85 streaming is disabled.
- The file-loading limit is `50 MiB`.
- Session export through `showDirectoryPicker()` remains available when supported.

---

## 23. Dynamic DOM Protection

A `MutationObserver` monitors newly inserted DOM elements.

Automatically removed element types:
- `IFRAME`
- `OBJECT`
- `EMBED`

Additional dynamically inserted elements may be removed when:
- Class name contains `ad-`
- Element ID contains `ads`
- Computed or inline `z-index` exceeds `1945`

Explicit exceptions include:
- Download anchors
- Fixed read-only textareas used by the copy fallback
- Script, style, and non-refresh meta elements

### Link and Navigation Restrictions
- Anchor `ping` attributes are removed.
- `dns-prefetch`, `preconnect`, `prefetch`, and `prerender` links are removed.
- Meta refresh elements are removed.
- Anchor navigation is blocked except for downloads, empty `href` values, and fragment links.

---

## 24. Emergency Termination Mechanism

### Keyboard Trigger
- `F12`

### Escape Sequence
- Four qualifying `Escape` key presses trigger termination.
- Automatically repeated key events are ignored.
- Each qualifying press must be more than `50` ms after the previous qualifying press.
- The sequence resets after `500` ms without another qualifying press.

### Touch Trigger
- Four or more simultaneous touch points trigger termination.

### Termination Behavior
When triggered:
- Current page loading is stopped.
- Active calculations, network requests, and self-tests are stopped.
- Hash, Base64, Base85, and verification workers are terminated.
- Input fields, Salt, HMAC key, comparison state, and result data are cleared.
- Document content is replaced with a blank page.
- Navigation to `https://www.google.com/` is attempted in both normal mode and isolation mode.
- Termination is reapplied when a marked history entry is restored.

---

## 25. Audit and Runtime State Reporting

The application tracks and can expose operational state including:
- Current processing status
- Session snapshot state
- Per-algorithm calculation state
- Current iteration and retained history count
- Current CRC64 variant
- Current Base85 variant
- Current Base64 validation mode
- Output conversion order and handoff mode
- Completed conversion stages
- Copy mode
- Continuous comparison state and matching iteration
- Salt state
- HMAC state
- Iteration mode
- Iteration target
- Input type
- File size
- Text grapheme count
- UTF-8 byte count
- Shannon entropy
- Character encoding
- Sanitization state
- Normalization state
- Hexadecimal case
- Grouping state
- Grouping size and separator
- Start and end characters
- Automatic file detection state
- Internet access mode and request history
- Network state
- Location state
- Battery state
- Isolation state
- Storage-isolation completeness
- Persistent-state cleanup status
- Web Cryptography API availability
- Automatic verification progress and results

### Refresh
- System clock: once per second while the page is visible.
- Other system information: on change.

---

## Deployment Endpoints

- GitHub Pages:
- https://d55681000.github.io/HASH-Generator/
- 
- Cloudflare Workers:
- https://hash-generatorg.d55681000.workers.dev/
- 
- Nekoweb:
- https://d55681000.nekoweb.org/





"This is a browser-based hash calculator made purely for fun. Honestly, I'm not quite sure how to describe it, so please treat it as something fun rather than a practical tool. Any brand names mentioned are just for laughs—none of it is real, and this project was created solely for my own personal satisfaction."


These tasks were completed through the combined efforts of Gemini 3.1 Pro, ChatGPT 5.6 Sol, and ChatGPT 6.3 Astra. I was just responsible for directing the work, copying and pasting, and putting everything together.

