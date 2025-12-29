# AI SSO Agent - Project Specification

**Vision:** Intelligent Single Sign-On agent with QR code enrollment and standard mobile authenticator integration

**Target:** MSPs managing multiple client environments with Entra ID
**Auth Methods:** QR codes + TOTP (Microsoft/Google Authenticator compatible)
**Intelligence:** AI-driven risk assessment and authentication decisions

---

## 🎯 PROJECT GOALS

### Primary Objectives:
1. **Simplify SSO enrollment** - QR code scan, instant setup
2. **Intelligent MFA** - AI decides when to challenge based on risk
3. **Universal compatibility** - Works with Microsoft/Google Authenticator
4. **MSP-friendly** - Multi-tenant, easy to deploy
5. **Secure & compliant** - Enterprise-grade security

### Key Features:
- ✅ QR code based enrollment
- ✅ TOTP (Time-based One-Time Password) support
- ✅ AI risk assessment engine
- ✅ Entra ID integration
- ✅ Session management
- ✅ Audit logging
- ✅ Multi-tenant architecture

---

## 🏗️ ARCHITECTURE

```
┌─────────────────────────────────────────────────────────┐
│                    AI SSO AGENT                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐    ┌──────────────┐   ┌───────────┐ │
│  │  QR Code     │    │  TOTP Engine │   │ AI Risk   │ │
│  │  Generator   │───▶│  (RFC 6238)  │◀──│ Assessor  │ │
│  └──────────────┘    └──────────────┘   └───────────┘ │
│         │                    │                 │       │
│         ▼                    ▼                 ▼       │
│  ┌─────────────────────────────────────────────────┐  │
│  │         Authentication Orchestrator             │  │
│  └─────────────────────────────────────────────────┘  │
│         │                    │                 │       │
│         ▼                    ▼                 ▼       │
│  ┌───────────┐      ┌──────────────┐   ┌──────────┐  │
│  │ Entra ID  │      │  Session     │   │  Audit   │  │
│  │ Connector │      │  Manager     │   │  Logger  │  │
│  └───────────┘      └──────────────┘   └──────────┘  │
│         │                                      │       │
└─────────┼──────────────────────────────────────┼───────┘
          ▼                                      ▼
    ┌──────────┐                          ┌──────────┐
    │ Entra ID │                          │ Log DB   │
    └──────────┘                          └──────────┘
          ▲
          │
    ┌─────┴──────┐
    │   User     │
    │  (Mobile)  │
    └────────────┘
```

---

## 🔐 AUTHENTICATION FLOW

### **Enrollment Flow:**

```
1. User Request
   ├─▶ Agent generates unique secret key
   ├─▶ Creates QR code containing:
   │   - Secret key
   │   - Account identifier
   │   - Issuer (company name)
   │   - Algorithm (SHA-1)
   ├─▶ Display QR code to user
   └─▶ User scans with Microsoft/Google Authenticator

2. User Opens Authenticator App
   ├─▶ Scan QR code
   ├─▶ App extracts secret + config
   ├─▶ Starts generating 6-digit codes
   └─▶ New code every 30 seconds (TOTP)

3. Verification
   ├─▶ User enters generated code
   ├─▶ Agent validates against secret
   ├─▶ Enrollment confirmed
   └─▶ Link to Entra ID account
```

### **Login Flow:**

```
1. User Initiates Login
   ├─▶ Username/email entered
   └─▶ AI Risk Assessment triggered

2. AI Risk Assessment
   ├─▶ Analyze context:
   │   - Location (usual/unusual?)
   │   - Device (known/new?)
   │   - Time (normal hours?)
   │   - Network (corporate/public?)
   │   - Behavior patterns
   │
   ├─▶ Calculate risk score (0-100)
   │
   └─▶ Decision:
       ├─▶ Low risk (0-30): Skip MFA, grant access
       ├─▶ Medium risk (31-70): Require TOTP code
       └─▶ High risk (71-100): Require TOTP + additional verification

3. MFA Challenge (if required)
   ├─▶ Prompt for TOTP code
   ├─▶ User opens authenticator app
   ├─▶ Enters current 6-digit code
   ├─▶ Agent validates:
   │   - Check code against secret
   │   - Verify time window (±30s tolerance)
   │   - Prevent replay attacks
   └─▶ Grant/deny access

4. Session Management
   ├─▶ Create session token
   ├─▶ Set expiration (risk-based)
   ├─▶ Store in secure session DB
   └─▶ Return to user
```

---

## 🤖 AI RISK ASSESSMENT ENGINE

### Risk Factors:

```python
# Pseudo-code for risk calculation
def calculate_risk_score(login_attempt):
    score = 0

    # Location risk (0-25 points)
    if location != user.usual_locations:
        score += 15
    if location.country != user.home_country:
        score += 10

    # Device risk (0-25 points)
    if device.fingerprint not in user.known_devices:
        score += 20
    if device.os_version.is_outdated():
        score += 5

    # Time risk (0-15 points)
    if time.hour < 6 or time.hour > 22:
        score += 10
    if time.day in ['saturday', 'sunday']:
        score += 5

    # Behavior risk (0-20 points)
    if failed_attempts_recent > 3:
        score += 15
    if time_since_last_login > 30_days:
        score += 5

    # Network risk (0-15 points)
    if network.is_public_wifi():
        score += 10
    if network.is_vpn() and not network.is_corporate_vpn():
        score += 5

    return min(score, 100)
```

### AI Enhancements:

**Phase 1: Rule-Based (Start here)**
- Static rules as above
- Clear, explainable
- Easy to debug

**Phase 2: ML-Assisted**
- Train on historical login data
- Anomaly detection
- User behavior profiling

**Phase 3: LLM-Powered**
- Natural language security policies
- Context-aware decisions
- Explain decisions to users/admins

---

## 🔧 TECHNICAL IMPLEMENTATION

### **Tech Stack:**

```
Backend:
- Python 3.12+
- FastAPI (REST API)
- PyOTP (TOTP implementation)
- qrcode (QR generation)
- SQLAlchemy (database ORM)
- Redis (session storage)

Authentication:
- MSAL (Microsoft Authentication Library)
- Entra ID Graph API
- JWT (session tokens)

Frontend (Admin Portal):
- React/Next.js
- Tailwind CSS
- QR code display
- Dashboard for risk monitoring

Mobile:
- Users use standard authenticator apps:
  - Microsoft Authenticator
  - Google Authenticator
  - Authy
  - Any RFC 6238 compatible app
```

### **Core Components:**

#### 1. QR Code Generator
```python
import pyotp
import qrcode
from io import BytesIO

def generate_qr_enrollment(user_email: str, issuer: str = "AI SSO Agent"):
    """Generate QR code for TOTP enrollment"""

    # Generate secret key (base32 encoded)
    secret = pyotp.random_base32()

    # Create TOTP URI
    totp_uri = pyotp.totp.TOTP(secret).provisioning_uri(
        name=user_email,
        issuer_name=issuer
    )

    # Generate QR code
    qr = qrcode.QRCode(version=1, box_size=10, border=5)
    qr.add_data(totp_uri)
    qr.make(fit=True)

    img = qr.make_image(fill_color="black", back_color="white")

    # Convert to bytes
    buf = BytesIO()
    img.save(buf, format='PNG')
    qr_bytes = buf.getvalue()

    return {
        "secret": secret,
        "qr_code": qr_bytes,
        "uri": totp_uri
    }
```

#### 2. TOTP Validator
```python
import pyotp
import time

def validate_totp(secret: str, code: str, window: int = 1) -> bool:
    """
    Validate TOTP code
    window: number of 30s intervals to check (±window)
    """
    totp = pyotp.TOTP(secret)

    # Verify with tolerance window
    return totp.verify(code, valid_window=window)

def get_current_code(secret: str) -> str:
    """Generate current TOTP code (for testing)"""
    totp = pyotp.TOTP(secret)
    return totp.now()
```

#### 3. AI Risk Assessor
```python
from dataclasses import dataclass
from typing import Dict

@dataclass
class LoginContext:
    user_id: str
    ip_address: str
    device_fingerprint: str
    location: Dict[str, str]
    timestamp: float
    user_agent: str

class RiskAssessor:
    def __init__(self, user_profile_db):
        self.user_db = user_profile_db

    def assess_risk(self, context: LoginContext) -> int:
        """Calculate risk score 0-100"""
        score = 0

        user_profile = self.user_db.get_profile(context.user_id)

        # Location risk
        if context.location not in user_profile.usual_locations:
            score += 20

        # Device risk
        if context.device_fingerprint not in user_profile.known_devices:
            score += 25

        # Time-based risk
        hour = time.localtime(context.timestamp).tm_hour
        if hour < 6 or hour > 22:
            score += 15

        # Add more factors...

        return min(score, 100)

    def get_mfa_requirement(self, risk_score: int) -> str:
        """Determine MFA requirement based on risk"""
        if risk_score < 30:
            return "NONE"
        elif risk_score < 70:
            return "TOTP"
        else:
            return "TOTP_PLUS_EMAIL"  # Extra verification
```

#### 4. Entra ID Integration
```python
from msal import ConfidentialClientApplication
import requests

class EntraIDConnector:
    def __init__(self, tenant_id: str, client_id: str, client_secret: str):
        self.tenant_id = tenant_id
        self.app = ConfidentialClientApplication(
            client_id,
            authority=f"https://login.microsoftonline.com/{tenant_id}",
            client_credential=client_secret
        )

    def get_user_info(self, email: str) -> Dict:
        """Get user info from Entra ID"""
        token = self.app.acquire_token_for_client(
            scopes=["https://graph.microsoft.com/.default"]
        )

        headers = {"Authorization": f"Bearer {token['access_token']}"}
        response = requests.get(
            f"https://graph.microsoft.com/v1.0/users/{email}",
            headers=headers
        )

        return response.json()

    def validate_user_exists(self, email: str) -> bool:
        """Check if user exists in Entra ID"""
        try:
            user = self.get_user_info(email)
            return user.get('id') is not None
        except:
            return False
```

---

## 📱 USER EXPERIENCE

### **Enrollment (First-time setup):**

```
1. Admin invites user
   └─▶ Email sent with enrollment link

2. User clicks link
   └─▶ Opens enrollment page

3. Page displays:
   ┌────────────────────────────────┐
   │  Set Up Two-Factor Auth        │
   ├────────────────────────────────┤
   │                                │
   │  1. Install an authenticator:  │
   │     • Microsoft Authenticator  │
   │     • Google Authenticator     │
   │                                │
   │  2. Scan this QR code:         │
   │     ┌─────────────┐            │
   │     │ ▓▓▓▓▓▓▓▓▓▓▓ │            │
   │     │ ▓▓▓▓▓▓▓▓▓▓▓ │            │
   │     │ ▓▓▓▓▓▓▓▓▓▓▓ │            │
   │     └─────────────┘            │
   │                                │
   │  3. Enter code to verify:      │
   │     [______]                   │
   │                                │
   │          [Verify]              │
   └────────────────────────────────┘

4. User scans QR with app
   └─▶ Authenticator app adds account

5. Enter 6-digit code
   └─▶ Verification successful!

6. Setup complete
   └─▶ Redirect to portal
```

### **Login (Subsequent access):**

```
1. User navigates to portal
   └─▶ Enter email

2. AI assesses risk
   ├─▶ Low risk: Proceed directly
   └─▶ Higher risk: Challenge with TOTP

3. If challenged:
   ┌────────────────────────────────┐
   │  Two-Factor Authentication     │
   ├────────────────────────────────┤
   │                                │
   │  Open your authenticator app   │
   │  and enter the 6-digit code:   │
   │                                │
   │     [_] [_] [_] [_] [_] [_]    │
   │                                │
   │  Code refreshes every 30s      │
   │                                │
   │          [Verify]              │
   │                                │
   │  Having trouble? [Get help]    │
   └────────────────────────────────┘

4. Code validated
   └─▶ Access granted!
```

---

## 🎨 ADMIN DASHBOARD

### **Features:**

1. **User Management**
   - View all enrolled users
   - Force re-enrollment
   - Disable/enable MFA per user
   - View user risk scores

2. **Risk Monitoring**
   - Real-time risk score distribution
   - Login attempt map (geographic)
   - Unusual activity alerts
   - Failed authentication log

3. **Policy Configuration**
   - Set risk thresholds
   - Configure MFA requirements
   - Whitelist trusted IPs/locations
   - Adjust TOTP window tolerance

4. **Audit Trail**
   - All authentication events
   - Risk decisions explained
   - Admin actions logged
   - Compliance reports

---

## 🔒 SECURITY CONSIDERATIONS

### **Critical Security Measures:**

1. **Secret Storage**
   ```python
   # NEVER store secrets in plaintext!
   # Use encryption at rest

   from cryptography.fernet import Fernet

   class SecretStore:
       def __init__(self, encryption_key: bytes):
           self.cipher = Fernet(encryption_key)

       def encrypt_secret(self, secret: str) -> bytes:
           return self.cipher.encrypt(secret.encode())

       def decrypt_secret(self, encrypted: bytes) -> str:
           return self.cipher.decrypt(encrypted).decode()
   ```

2. **Replay Attack Prevention**
   ```python
   # Track used TOTP codes
   used_codes_cache = {}  # Redis in production

   def validate_totp_once(user_id: str, code: str, secret: str) -> bool:
       # Check if code already used
       cache_key = f"{user_id}:{code}"
       if cache_key in used_codes_cache:
           return False  # Replay attack!

       # Validate code
       if validate_totp(secret, code):
           # Mark as used (expires in 60s)
           used_codes_cache[cache_key] = time.time()
           return True

       return False
   ```

3. **Rate Limiting**
   ```python
   from fastapi_limiter import FastAPILimiter

   # Limit MFA attempts
   @app.post("/auth/verify")
   @limiter.limit("5/minute")  # Max 5 attempts per minute
   async def verify_mfa(request: Request):
       # ... verification logic
   ```

4. **Secure Session Management**
   ```python
   import jwt
   from datetime import datetime, timedelta

   def create_session_token(user_id: str, risk_score: int) -> str:
       # Higher risk = shorter session
       if risk_score < 30:
           expires = timedelta(hours=24)
       elif risk_score < 70:
           expires = timedelta(hours=8)
       else:
           expires = timedelta(hours=1)

       payload = {
           "user_id": user_id,
           "exp": datetime.utcnow() + expires,
           "risk_score": risk_score
       }

       return jwt.encode(payload, SECRET_KEY, algorithm="HS256")
   ```

---

## 📊 DATABASE SCHEMA

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    entra_id VARCHAR(255),
    totp_secret_encrypted BYTEA,
    enrolled_at TIMESTAMP,
    last_login TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

-- User profiles (for risk assessment)
CREATE TABLE user_profiles (
    user_id UUID REFERENCES users(id),
    usual_locations JSONB,  -- Array of location objects
    known_devices JSONB,    -- Array of device fingerprints
    typical_hours JSONB,    -- Login hour patterns
    updated_at TIMESTAMP
);

-- Login attempts (audit log)
CREATE TABLE login_attempts (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    timestamp TIMESTAMP,
    ip_address INET,
    location JSONB,
    device_fingerprint VARCHAR(255),
    risk_score INTEGER,
    mfa_required BOOLEAN,
    mfa_success BOOLEAN,
    success BOOLEAN,
    failure_reason VARCHAR(255)
);

-- Sessions
CREATE TABLE sessions (
    token_hash VARCHAR(255) PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    created_at TIMESTAMP,
    expires_at TIMESTAMP,
    ip_address INET,
    device_fingerprint VARCHAR(255)
);
```

---

## 🚀 IMPLEMENTATION ROADMAP

### **Phase 1: MVP (Weeks 1-3)**
```
□ Core TOTP functionality
  - QR code generation
  - Code validation
  - Secret storage (encrypted)

□ Basic authentication API
  - /enroll endpoint
  - /verify endpoint
  - JWT session tokens

□ Simple UI
  - Enrollment page
  - Login page

□ PostgreSQL database
  - User table
  - Basic schema

Goal: Working TOTP auth, no AI yet
```

### **Phase 2: AI Risk Engine (Weeks 4-5)**
```
□ Risk assessment logic
  - Location tracking
  - Device fingerprinting
  - Time-based analysis

□ Dynamic MFA decisions
  - Risk score calculation
  - MFA requirement logic

□ User profiling
  - Track login patterns
  - Build normal behavior baseline

Goal: Intelligent auth decisions
```

### **Phase 3: Entra ID Integration (Week 6)**
```
□ MSAL implementation
  - Client credential flow
  - Graph API integration

□ User sync
  - Pull users from Entra
  - Validate against directory

□ SSO flow
  - OAuth2/OIDC integration
  - Token exchange

Goal: Works with Microsoft ecosystem
```

### **Phase 4: Admin Dashboard (Weeks 7-8)**
```
□ User management UI
□ Risk monitoring dashboard
□ Policy configuration
□ Audit trail viewer

Goal: Admin-friendly interface
```

### **Phase 5: Production Hardening (Week 9-10)**
```
□ Security audit
□ Performance optimization
□ Rate limiting
□ Error handling
□ Documentation
□ Deployment automation

Goal: Production-ready
```

---

## 🧪 TESTING PLAN

### **Unit Tests:**
```python
# test_totp.py
def test_totp_generation():
    secret = pyotp.random_base32()
    totp = pyotp.TOTP(secret)
    code = totp.now()
    assert validate_totp(secret, code) == True

def test_totp_invalid_code():
    secret = pyotp.random_base32()
    assert validate_totp(secret, "000000") == False

def test_qr_generation():
    result = generate_qr_enrollment("user@example.com")
    assert "secret" in result
    assert "qr_code" in result
    assert len(result["secret"]) == 32  # Base32 encoded
```

### **Integration Tests:**
```python
# test_auth_flow.py
async def test_full_enrollment_flow():
    # Generate QR
    enrollment = await client.post("/enroll", json={"email": "test@example.com"})
    secret = enrollment.json()["secret"]

    # Generate valid code
    code = pyotp.TOTP(secret).now()

    # Verify enrollment
    verify = await client.post("/verify-enrollment", json={
        "email": "test@example.com",
        "code": code
    })

    assert verify.status_code == 200
```

### **Risk Assessment Tests:**
```python
def test_risk_score_new_location():
    context = LoginContext(
        user_id="user123",
        ip_address="1.2.3.4",
        location={"country": "Unknown"},
        # ...
    )

    assessor = RiskAssessor(mock_user_db)
    score = assessor.assess_risk(context)

    assert score > 30  # Should trigger MFA
```

---

## 💰 MSP VALUE PROPOSITION

### **Why MSPs Will Love This:**

1. **Reduces Support Tickets**
   - Fewer password resets
   - Self-service MFA enrollment
   - Less account lockouts

2. **Improves Security**
   - MFA for all users
   - AI detects suspicious logins
   - Compliance (NIST, ISO 27001)

3. **Saves Time**
   - Automated enrollment
   - No manual MFA provisioning
   - Risk-based auth (don't bother users unnecessarily)

4. **Cost Effective**
   - No per-user licensing
   - Works with free authenticator apps
   - Self-hosted option

### **Pricing Model (When Ready):**
```
Tier 1: Self-Hosted (Free/Open Source)
- Core features
- Community support
- Your own infrastructure

Tier 2: MSP Lite ($99/month)
- Up to 50 users
- Cloud-hosted
- Email support
- Basic dashboard

Tier 3: MSP Pro ($299/month)
- Up to 250 users
- Advanced AI features
- Priority support
- Custom branding
- Multi-tenant

Tier 4: Enterprise (Custom)
- Unlimited users
- Dedicated instance
- SLA guarantee
- Professional services
```

---

## 🎯 NEXT STEPS

**To build this, we need to:**

1. **Set up dev environment**
   ```bash
   pip install fastapi uvicorn pyotp qrcode sqlalchemy redis msal
   ```

2. **Start with MVP**
   - Get TOTP working first
   - Basic enrollment/verification
   - Test with your phone!

3. **Iterate and enhance**
   - Add AI risk layer
   - Integrate Entra ID
   - Build admin UI

4. **Test with real MSP scenario**
   - Your own auth?
   - Test client?

**Want to start coding this?**

I can help you build it piece by piece! 🚀

---

*This could be THE product that combines your AI/ML skills with MSP domain knowledge!*
