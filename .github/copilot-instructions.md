# Copilot Instructions for Project 5B - @Sign Encryption/Decryption on Pico W

## Project Overview
MicroPython project for Raspberry Pi Pico W that implements secure encryption/decryption using @Sign's atPlatform. The system authenticates with an @Sign secondary, performs RSA signing with PKAM protocol, and tests AES encryption/decryption on embedded hardware.

## Architecture & Key Components

### Core Application Flow (`project 5b/main.py`)
- **Entry point**: `main()` reads config → connects to WiFi → initializes @Sign REPL or performs authentication
- **Config layer**: `read_settings()` loads WiFi/atSign credentials from `settings.json`; `read_key(atSign)` loads PEM-encoded keys from `keys/@{atSign}_key.atKeys`
- **Network layer**: 
  - `find_secondary(atSign)` queries `root.atsign.org:64` for secondary address
  - `connect_to_secondary(secondary)` establishes SSL socket to secondary with non-blocking I/O
  - `send_verb(skt, verb)` writes commands and parses multi-line responses (splits on `\n`)
- **Auth flow**: PKAM (Public Key Authentication Method) uses RSA to sign challenge from `from:@atSign` response
- **Temperature sensor**: `measure_temp()` reads onboard ADC (pin 4), converts to Celsius using calibration formula

### Cryptography Modules
- **[aes.py](project%205b/aes.py)**: `aes_decrypt(encryptedText, selfEncryptionKey)` uses MicroPython's `ucryptolib` with AES-CTR mode (IV is all zeros), base64-encoded inputs
- **[pem_service.py](project%205b/pem_service.py)**: ASN.1 parsing to extract RSA parameters from PEM-encoded private keys; used by option 3 to extract and save privateKey array to settings.json
- **Third-party RSA**: `lib/third_party/rsa/` contains RSA signing implementation; imported as `from third_party import rsa`

### Test Suite Structure
- **[aes_test_cases.py](project%205b/aes_test_cases.py)**: Unit tests for helper utilities (hex/base64 conversion) using `unittest`
- **[main_test_cases.py](project%205b/main_test_cases.py)**: Integration tests for config/key loading, secondary lookup, RSA signing with real @Sign credentials

## Critical Patterns & Conventions

### String Encoding/Decoding
- All encrypted data uses base64 encoding (binascii.a2b_base64, b2a_base64)
- Base64 padding stripped before URL-safe encoding in `b42_urlsafe_encode()` (replace `+` → `-`, `/` → `_`)
- Temperature data written as plaintext strings to socket

### Global State Management
- Main.py uses global variables for keys, credentials, sensor reference
- Keys must be decrypted from `settings.json` via `aes_decrypt()` before RSA operations

### WiFi/Network Notes
- Non-blocking sockets used for SSL connections (expect errno 119 = EINPROGRESS)
- Single-threaded REPL: responses buffered and split on `\n` delimiter
- Time synchronization via `ntp_client.sync_time()` before any timestamp-based operations

### Configuration Files
- `settings.json`: WiFi SSID, password, @Sign handle, and RSA privateKey as 5-element array [n, e, d, p, q]
- `keys/@{atSign}_key.atKeys`: JSON with encrypted key material (aesEncryptPrivateKey, aesEncryptPublicKey, aesPkamPrivateKey, aesPkamPublicKey, selfEncryptionKey)

## Running & Testing

### Deployment (Thonny IDE on Pico W)
1. Flash latest `firmware.uf2` from `atsign-foundation/micropython` (must have AES-CTR patch)
2. Place all Python files in Pico filesystem
3. Configure `settings.json` with WiFi credentials and @Sign handle
4. Place `.atKeys` file in `keys/` directory
5. Run `main.py` → select option 3 to extract privateKey from PEM → restart → select option 2 for automated PKAM auth

### Test Execution
- Run `aes_test_cases.py` directly in Thonny (tests base64/hex conversions)
- Run `main_test_cases.py` directly in Thonny (integration tests require valid @Sign config and network connectivity)

## Important Gotchas

- **MicroPython compatibility**: Uses `ucryptolib` (non-standard), `ujson`, `ussl`, `usocket` - not available in standard Python
- **Key extraction timing**: Option 3 must run once to populate `settings.json` with privateKey before authentication works
- **Socket parsing**: `send_verb()` assumes response has exactly 2 lines (`parts[0]` = data, `parts[1]` = next prompt); errors break REPL
- **RSA key format**: Private key stored as 5-element integer array (n, e, d, p, q), not PEM or standard formats
- **IV hardcoded**: AES-CTR uses all-zero IV (security consideration for production use)

## Key Files Reference

- **[lib/atclient.py](project%205b/lib/atclient.py)**: Client utilities (inspect for network helpers)
- **[lib/third_party/rsa/](project%205b/lib/third_party/rsa/)**: Full RSA library (sign, verify functions in core.py)
- **[ntp_client.py](project%205b/ntp_client.py)**: NTP time sync for @Sign secondary timestamps
