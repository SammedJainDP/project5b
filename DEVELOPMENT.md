# Development Guide - Project 5B

## Setup Instructions

### Prerequisites
- Raspberry Pi Pico W
- Thonny IDE (or equivalent MicroPython IDE)
- Python 3.8+
- An @Sign account (from https://atsign.com)
- USB cable for Pico W

### Initial Setup

1. **Flash MicroPython Firmware**
   - Download the latest AES-CTR patched firmware from https://github.com/atsign-foundation/micropython/releases
   - It MUST include the AES-CTR patch (non-standard in base MicroPython)
   - Flash using Thonny: Tools → Options → Interpreter → Install or update firmware

2. **Clone and Prepare Repository**
   ```bash
   git clone <repo-url>
   cd project5b
   ```

3. **Get Your @Sign Credentials**
   - Create an @Sign account at https://atsign.com
   - Download the `.atKeys` file for your secondary
   - Create `project 5b/keys/@yourhandle_key.atKeys` (note: no @ symbol in filename)

4. **Configure Settings**
   - Copy `project 5b/settings.json` and fill in:
     - WiFi SSID and password
     - Your @Sign handle (e.g., `@77passingamateur`)
     - Leave `privateKey` as empty array `[]` initially

5. **Extract Private Key (Critical First Run)**
   - Connect Pico W via USB
   - Copy all files to Pico W filesystem using Thonny
   - Run `project 5b/main.py`
   - Select option 3: "Get privateKey for @yourhandle"
   - This decrypts the PEM key and saves to `settings.json`
   - **Restart** and proceed with authentication

## File Structure

```
project 5b/
├── main.py                 # Entry point - WiFi, authentication, REPL, temperature logging
├── aes.py                  # AES-CTR decryption for @Sign encrypted keys
├── aes1.py                 # Alternative AES implementation with encryption
├── pem_service.py          # ASN.1 parser for extracting RSA params from PEM
├── ntp_client.py           # NTP time synchronization
├── settings.json           # Configuration (WiFi, @Sign, private key)
├── aes_test_cases.py       # Unit tests for encoding/decoding
├── main_test_cases.py      # Integration tests (requires network + @Sign)
└── lib/
    ├── atclient.py         # Network utilities
    ├── uasn1.py            # ASN.1 parsing library
    ├── unittest.py         # Unit testing framework
    └── third_party/
        └── rsa/            # Full RSA library (sign, verify)
```

## Common Tasks

### Running the Main Application

```
1. Connect Pico W via USB
2. Open main.py in Thonny
3. Click "Run" or F5
4. Choose from menu:
   - Option 1: REPL (manual commands)
   - Option 2: Auto PKAM auth + commands
   - Option 3: Extract private key (first run only)
   - Option 4: Temperature sensor menu
   - Option 5: Exit
```

### Running Tests

**Unit Tests (AES):**
- No network required
- Open `aes_test_cases.py` → Run
- Tests hex/base64 conversion functions

**Integration Tests (Full Auth):**
- Requires WiFi, @Sign credentials, and network
- Open `main_test_cases.py` → Run
- Tests config loading, secondary lookup, RSA signing

### Debugging Socket Issues

If you get connection errors:

1. **Secondary Lookup Fails**
   - Verify WiFi is connected (check SSID/password in settings.json)
   - Ensure NTP time sync succeeded (see ntp_client.py)
   - Try again - root server may be slow

2. **SSL Connection Fails**
   - Check secondary address is valid (printed to REPL)
   - Verify Pico W has internet access
   - Check that non-blocking socket error handling is correct (errno 119 = EINPROGRESS)

3. **PKAM Auth Fails**
   - Confirm `privateKey` array is populated in settings.json
   - If not, re-run option 3 to extract from PEM
   - Verify RSA signing is working (can take up to 1 minute)

## Code Patterns

### Error Handling
- Configuration functions (`read_settings`, `read_key`) exit on missing files
- Network functions propagate `OSError` (except errno 119)
- Socket operations use non-blocking mode with `setblocking(False)`

### Encoding/Decoding
- Encrypted data: base64 → binary → AES decrypt → UTF-8 string
- Signatures: binary → base64 → URL-safe (replace +/- and /\_)
- Commands sent as plaintext with `\r\n` delimiter

### Global State
- `ssid`, `password`, `atSign`, `privateKey`, encryption keys loaded at startup
- `sensor_temp` ADC initialized globally
- WiFi connection persists during entire session

## Security Considerations

⚠️ **This is a learning/test project. NOT for production use:**

1. **Hardcoded IV**: AES-CTR uses all-zero IV (encrypts identically each time)
2. **Plaintext Config**: `settings.json` contains WiFi credentials in plaintext
3. **No Certificate Validation**: SSL connection doesn't validate server certificate
4. **Key Storage**: Private key stored in JSON (not encrypted on Pico)

For production:
- Use random IV for each encryption
- Encrypt configuration files
- Validate SSL certificates
- Store keys in secure storage (TPM, etc.)

## Tips for Development

### Memory Management
- Pico W has limited RAM (264 KB)
- MicroPython uses more memory than C
- If running out of memory, try:
  - Reducing RSA key size (currently 2048-bit)
  - Deleting unused imports after use
  - Using compiled .mpy files

### Testing Locally (CPython)
- Some code can run on standard Python with mocking:
  ```python
  # Mock MicroPython libraries
  import sys
  sys.modules['ucryptolib'] = MagicMock()
  sys.modules['ussl'] = MagicMock()
  sys.modules['usocket'] = MagicMock()
  ```
- Test hex/base64 conversion functions without Pico

### Adding Features
- Follow function docstring format (args, returns, raises)
- Add error handling for file I/O and network operations
- Update copilot-instructions.md if changing architecture
- Update DEVELOPMENT.md if adding new workflows

## References

- [Raspberry Pi Pico W Docs](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html)
- [@Sign Docs](https://docs.atsign.com)
- [MicroPython Documentation](https://docs.micropython.org)
- [Thonny IDE](https://thonny.org)

## Troubleshooting Checklist

- [ ] Firmware has AES-CTR patch (check in Thonny)
- [ ] All Python files copied to Pico W
- [ ] settings.json configured with valid WiFi
- [ ] .atKeys file placed in `keys/` directory
- [ ] Option 3 run to extract privateKey
- [ ] Pico W connected to internet
- [ ] Time is synchronized (NTP)
- [ ] Secondary address resolved from root server
- [ ] SSL connection established to secondary

## Contact & Support

For issues:
1. Check the error message in REPL
2. Review relevant section in DEVELOPMENT.md
3. Check copilot-instructions.md for architecture details
4. Inspect the specific error handling in affected function
