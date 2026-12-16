# Apple WebKit Master Bug Hunter

> **MISSION: Hunt the highest-paying Apple vulnerabilities with maximum intensity.**

Expert-level vulnerability research skill for Apple WebKit, Safari, JavaScriptCore, and iOS/macOS kernel exploitation. Combines 500+ CVEs, full exploit chains, and advanced hunting techniques optimized for **$2,000,000+ bounty targets**.

## Primary Objective

**Find zero-click, network-attack-to-kernel exploit chains worth $2,000,000+**

Secondary targets:
- Safari → Kernel chains: **$1,000,000**
- Zero-click iCloud attacks: **$1,000,000**  
- Wireless proximity → AP: **$1,000,000**
- App sandbox → Kernel: **$500,000**
- Safari → Sandbox escape: **$300,000**

With Lockdown Mode bypass: **2x multiplier** (up to $5,000,000+)

## Trigger Conditions

Activate this skill when:
- Hunting vulnerabilities in Safari, WebKit, or JavaScriptCore
- Analyzing iOS/macOS kernel bugs
- Building WebKit → Kernel exploit chains
- Fuzzing browser engines
- Reverse engineering Apple security patches
- Preparing Apple Security Bounty submissions

---

## Part 0: HIGH-VALUE ATTACK VECTORS (Hunt These First)

### 0.1 $2,000,000 Targets: Zero-Click Network → Kernel

**Attack Chain Template**:
```
Entry: iMessage / Mail / AirDrop / Push Notification
  ↓ Zero-click trigger (no user interaction)
Stage 1: Parser bug (image, font, media, PDF)
  ↓ Memory corruption
Stage 2: Sandbox escape
  ↓ IPC/driver bug
Stage 3: Kernel privilege escalation
  ↓ Race condition / UAF / type confusion
Result: Full device compromise
```

**Historic Examples**:
- Operation Triangulation: iMessage → FontParser → Kernel ($2M class)
- FORCEDENTRY: iMessage → JBIG2 → Kernel ($2M class)
- DarkSword: Safari → JSC → GPU → Kernel ($1M-2M class)

**Current Hunting Targets**:
```
Zero-Click Entry Points:
├── iMessage attachments (images, PDFs, vCards, links)
├── Mail.app (HTML rendering, attachments)
├── AirDrop (file parsing)
├── Safari push notifications
├── Shared albums / Photo stream
├── FaceTime call initiation
├── HomeKit accessory pairing
└── CarPlay handoff

Parser Components (High Bug Density):
├── ImageIO (DNG, HEIC, WebP, TIFF, RAW)
├── CoreGraphics (PDF, JBIG2, fonts)
├── FontParser (TrueType, OpenType, ADJUST)
├── AVFoundation (video codecs)
├── CoreMedia (audio processing)
├── PDFKit
└── vCard/CalDAV parsers
```

### 0.2 $1,000,000 Targets: Safari → Kernel

**Attack Chain Template**:
```
Entry: Malicious website visit
  ↓ User clicks link or visits page
Stage 1: WebKit/JSC RCE
  ↓ JIT bug / DOM UAF / type confusion  
Stage 2: Renderer sandbox escape
  ↓ IPC bug to GPU/Network process
Stage 3: Kernel privilege escalation
  ↓ IOKit driver / vm_map / Mach IPC
Result: Full device compromise from web page
```

**Current Hunting Targets**:
```
JSC JIT Compiler (Highest Value):
├── DFG speculation failures
├── FTL optimization bugs
├── B3 ReduceStrength phase
├── Type inference errors
├── Side-effect modeling gaps
├── Store barrier omissions
└── WebAssembly compiler

WebCore (DOM/Rendering):
├── DOM tree mutation during callbacks
├── CSS parsing edge cases
├── SVG rendering pipeline
├── WebGL/ANGLE (GPU process escape)
├── IndexedDB cross-thread issues
└── Service Worker lifecycle

IPC Attack Surface:
├── CoreIPC message handlers
├── GPU process entry points
├── Network process handlers
└── XPC service boundaries
```

### 0.3 $1,000,000 Targets: Wireless Proximity → AP

**Attack Vectors**:
```
Wireless Components:
├── AWDL (Apple Wireless Direct Link)
├── Bluetooth LE protocols
├── Wi-Fi driver / 802.11 stack
├── NFC / Apple Pay
├── UWB (Ultra-Wideband)
├── AirPlay / AirDrop
└── Find My network

Historic Examples:
├── CVE-2020-9844: AWDL heap overflow (Ian Beer)
├── BlueBorne variants
└── Baseband vulnerabilities
```

### 0.4 $500,000 Targets: App Sandbox → Kernel

**Attack Chain Template**:
```
Entry: Malicious app installed
  ↓ App Store or enterprise distribution
Stage 1: Sandbox escape primitive
  ↓ XPC bug / entitlement abuse
Stage 2: Kernel privilege escalation
  ↓ IOKit / Mach IPC / vm_map
Result: Full device compromise from app
```

**Hunting Targets**:
```
Sandbox-Reachable IOKit:
├── IOSurface (many historic bugs)
├── AGX GPU driver
├── AppleSPU
├── AppleAVE
├── AppleANE (Neural Engine)
├── IOMobileFrameBuffer
└── IOAccelerator

XPC Services:
├── System daemons with weak validation
├── Entitlement confusion
├── Serialization bugs
└── TOCTOU in file operations
```

### 0.5 Bonus Stacking Strategy

```
Maximum Payout Formula:
Base Reward × (1 + Beta Bonus) × (1 + Lockdown Bonus)

Example: Zero-click kernel chain
├── Base: $2,000,000
├── + Beta (50%): $3,000,000
├── + Lockdown (100%): $4,000,000
├── + Beta + Lockdown (150%): $5,000,000
└── + Discretionary: $5,000,000+

ACTION: Always test on:
1. Latest stable release
2. Latest developer beta
3. Latest public beta
4. With Lockdown Mode enabled
```

---

## Part 1: WebKit Attack Surface Map

### 1.1 JavaScriptCore (JSC) - Highest Value Target

**JIT Compilers (Priority Order)**:
1. **DFG (Data Flow Graph)** - Mid-tier JIT, most exploited
2. **FTL (Faster Than Light)** - High-tier, complex optimizations
3. **B3 (Bare Bones Backend)** - IR for FTL
4. **Baseline JIT** - Lower complexity

**Critical Bug Classes**:

| Bug Class | Description | Example CVEs |
|-----------|-------------|--------------|
| Type Confusion | JIT assumes wrong object type | CVE-2024-23222, CVE-2022-42856, CVE-2019-8506 |
| Side-Effect Modeling | JIT thinks op is side-effect-free | CVE-2025-43529, Linus Henze regex bug |
| Store Barrier Missing | GC collects live object | CVE-2025-43529 (DarkSword) |
| Bounds Check Elimination | Incorrect range analysis | CVE-2021-30734 |
| CSE (Common Subexpression) | Stale node replacement | CVE-2019-8765 |

**JSC Exploitation Primitives**:
```
1. addrof(obj)     - Leak object address
2. fakeobj(addr)   - Create fake object at address  
3. Arbitrary R/W   - Via corrupted butterfly/ArrayBuffer
4. Code Execution  - Write shellcode to JIT region (RWX on older iOS)
```

### 1.2 WebCore (DOM/Rendering)

**High-Value Components**:
- DOM tree manipulation (insertBefore, appendChild)
- CSS parsing and style resolution
- SVG rendering pipeline
- HTML5 parser state machine
- Shadow DOM boundaries

**Common Patterns**:
```
Use-After-Free Triggers:
├── Event handler callbacks during layout
├── Mutation observers firing mid-operation
├── GC during structured clone
├── Cross-thread IDB operations
└── Frame detachment races
```

### 1.3 WebKit IPC (Sandbox Escape Path)

**Process Architecture**:
```
WebContent Process (tightest sandbox)
    ↓ IPC
GPU Process (looser sandbox) 
    ↓ IPC
Networking Process
    ↓ IPC  
UI Process (unsandboxed)
```

**Key Attack Surface**:
- CoreIPC message handlers
- Mach port operations
- Shared memory regions
- XPC services

---

## Part 2: Critical CVE Database

### 2.1 Actively Exploited Zero-Days (2024-2026)

```yaml
CVE-2025-43529:
  type: Use-After-Free
  component: JSC DFG JIT
  cvss: 9.8
  chain: DarkSword
  technique: Missing store barrier in DFG optimization
  targets: iOS 18.4-18.7.2, iOS 26.0-26.1
  
CVE-2025-14174:
  type: Out-of-Bounds Write
  component: ANGLE (WebGL)
  cvss: High
  chain: DarkSword (GPU sandbox escape)
  technique: Metal layer parameter validation failure
  
CVE-2025-24201:
  type: Out-of-Bounds Write  
  component: WebKit
  chain: Standalone sandbox escape
  targets: iOS < 18.3.2
  
CVE-2024-23222:
  type: Type Confusion
  component: JSC
  chain: Coruna exploit kit
  technique: TOCTOU in DFG compiler
  targets: iOS 16.6-17.2.1

CVE-2023-32435:
  type: Memory Corruption
  component: WebKit
  chain: Operation Triangulation
  technique: Zero-click via iMessage
  
CVE-2021-30858:
  type: Use-After-Free
  component: IndexedDB
  technique: Cross-thread raw reference
```

### 2.2 UXSS (Universal XSS) Patterns

```yaml
Frame-Based UXSS:
  - CVE-2017-2528: CachedFrame opener inheritance
  - CVE-2017-2549: Frame loading interaction
  - CVE-2017-2363: FrameLoader::clear
  - CVE-2019-8690: XSLT + nested document replacement

Navigation/History UXSS:  
  - CVE-2026-20643: Navigation API cross-origin leak
  - CVE-2017-2480: Synchronous page load

Modal/Dialog UXSS:
  - CVE-2019-8649: showModalDialog abuse
```

### 2.3 CSP Bypass Vulnerabilities

```yaml
CVE-2026-28907:
  discoverer: Apex AI + Claude
  age: 13 years undetected
  fixed: iOS 26.5

CVE-2026-28958:
  discoverer: Apex AI + Claude  
  type: Independent CSP bypass
  fixed: iOS 26.5

CVE-2024-23263:
  technique: multipart/x-mixed-replace response
  fixed: iOS 16.7.6
```

---

## Part 3: iOS/macOS Kernel Exploitation

### 3.1 XNU Kernel Attack Surface

**Sandbox-Reachable Drivers** (Priority Targets):

| Driver | User Client | Bug History |
|--------|-------------|-------------|
| IOSurface | IOSurfaceRootUserClient | CVE-2016-4625, CVE-2017-13861 |
| AGX (GPU) | AGXAccelerator | CVE-2019 chain, CVE-2025-24257 |
| AppleSPU | AppleSPUHIDDriverUserClient | CVE-2022-32917, CVE-2023-41984 |
| AppleAVE | AppleAVEDriver | CVE-2019-8795 chain |
| AppleANE | ANECompilerService | CVE-2026-43748 (CVSS 9.8) |
| IOMobileFrameBuffer | Direct | CVE-2021-30883, CVE-2022-22587 |

### 3.2 Kernel Vulnerability Classes

**Virtual Memory (vm_map)**:
```yaml
CVE-2025-31219:
  type: Race condition (missing vm_map_lock)
  cvss: 8.8
  primitive: LPE

CVE-2025-43510:
  type: COW bypass
  chain: DarkSword
  
CVE-2023-32434:
  type: Integer overflow (mach_make_memory_entry)
  chain: Operation Triangulation
  primitive: Physical memory R/W
```

**Mach IPC**:
```yaml
CVE-2019-6225 (voucher_swap):
  type: Use-After-Free
  technique: MIG lifetime violation
  primitive: Fake kernel task port
  
CVE-2020-27950:
  type: Info leak
  technique: Uninitialized message trailers
  primitive: KASLR defeat
  
CVE-2017-13861:
  type: Double free
  technique: IOSurface MIG ownership
  primitive: Dangling port
```

**Race Conditions**:
```yaml
CVE-2025-24118:
  type: TOCTOU (credential pointer)
  cvss: 9.8
  technique: SMR non-atomic update
  
CVE-2025-43520:
  type: VFS race
  chain: DarkSword kernel stage
  primitive: vnode UAF → kernel R/W
```

### 3.3 KASLR Bypass Techniques

| CVE | Method | Component |
|-----|--------|-----------|
| CVE-2026-20695 | IOKit heap pointer leak | IOKit |
| CVE-2026-65343 | AppleKeyStore OOB read | SEP control messages |
| CVE-2024-54507 | sysctl UDP logging leak | Network stack |
| CVE-2016-4655 | OSUnserializeBinary | Pegasus chain |

### 3.4 Mitigation Bypass Research

**PPL (Page Protection Layer)**:
```yaml
CVE-2023-38606:
  technique: Undocumented MMIO hardware registers
  chips: A12-A16
  discovery: Operation Triangulation
  mitigation: Apple added to pmap-io-ranges
```

**PAC (Pointer Authentication)**:
```yaml
CVE-2025-31201:
  technique: RPAC code path removal
  chain: CoreAudio zero-click
  
CVE-2024-27834:
  technique: JIT signing gadget (PACIB)
  method: wasmToEmbedderStub hijack
  
CVE-2022-26766:
  discoverer: Linus Henze
  fixed: iOS 15.5
```

**StructureID Randomization**:
```
Bypass Methods:
├── StructureID oracle (JIT behavior probing)
├── Leak valid ID from memory
├── Use code paths that skip ID checks
└── Brute force (2^7 entropy = 128 attempts)
```

**Gigacage**:
```
Limitations:
├── Only cages ArrayBuffer backing stores
├── JSArray butterflies NOT caged
├── 4GB boundary (32-bit offsets)
└── Large allocations outside zone_map
```

---

## Part 4: Full Exploit Chain Analysis

### 4.1 DarkSword Chain (2025-2026)

```
Stage 1: WebKit RCE
├── CVE-2025-43529 (JSC DFG UAF)
├── OR CVE-2025-31277 (JSC OOB)
└── Primitive: addrof/fakeobj → arbitrary R/W

Stage 2: WebContent Sandbox Escape  
├── CVE-2025-14174 (ANGLE OOB write)
└── Target: GPU Process (looser sandbox)

Stage 3: GPU → System Service
├── CVE-2025-43510 (vm_map COW bypass)
└── Target: mediaplaybackd

Stage 4: Kernel Privilege Escalation
├── CVE-2025-43520 (XNU VFS race)
└── Primitive: Kernel R/W

Stage 5: Post-Exploitation
├── CVE-2026-20700 (dyld memory corruption)
├── Disable AMFI
├── Load unsigned code
└── Deploy GHOSTBLADE implant
```

### 4.2 Operation Triangulation Chain (2023)

```
Stage 1: Zero-Click Entry (iMessage)
├── CVE-2023-41990 (FontParser ADJUST instruction)
└── No user interaction required

Stage 2: WebKit RCE
├── CVE-2023-32435 (Memory corruption)
└── Execute shellcode

Stage 3: Kernel Integer Overflow
├── CVE-2023-32434 (mach_vm)
└── Primitive: User-space physical memory R/W

Stage 4: PPL Bypass (Hardware)
├── CVE-2023-38606 
├── Undocumented MMIO registers (A12-A16)
└── Direct cache manipulation

Stage 5: Spyware Deployment
├── Microphone/camera access
├── Keychain extraction
├── Location tracking
└── File system access
```

### 4.3 FORCEDENTRY/Pegasus (2021)

```
Stage 1: Zero-Click Entry (iMessage)
├── CVE-2021-30860 (CoreGraphics JBIG2)
├── Malicious PDF in iMessage
└── Heap OOB write in JBIG2 decoder

Stage 2: Sandbox Escape + Kernel
├── Technique: Unknown (not fully public)
├── PAC bypass method undisclosed
└── KASLR defeat method undisclosed

Stage 3: Spyware Deployment
└── Pegasus implant installation
```

---

## Part 5: Fuzzing & Hunting Methodology

### 5.1 Fuzzing Tools

**Fuzzilli (JSC Primary)**:
```bash
# Build WebKit with fuzzing support
cd WebKit
Tools/Scripts/build-jsc --jsc-only --debug --fuzzilli

# Run Fuzzilli
./Fuzzilli --profile=jsc \
  --storagePath=/tmp/fuzz_corpus \
  --exportStatistics \
  WebKitBuild/Debug/bin/jsc
```

**Domato (DOM/CSS)**:
```bash
# Grammar-based generation
python3 domato/generator.py \
  --template html \
  --count 10000 \
  --output corpus/
```

**AFL++ for WebKit**:
```bash
# Compile with AFL instrumentation
CC=afl-clang-fast CXX=afl-clang-fast++ \
  Tools/Scripts/build-webkit --jsc-only

# Fuzz
afl-fuzz -i seeds/ -o findings/ \
  -- ./jsc @@
```

### 5.2 Variant Analysis Workflow

```
1. Get CVE patch commit
   └── git log --grep="CVE-XXXX-XXXXX" WebKit/

2. Analyze the fix
   └── git show <commit> | less

3. Search for similar patterns
   └── grep -r "pattern_from_fix" Source/

4. Build test case
   └── Craft minimal reproducer

5. Verify on latest
   └── Test against current WebKit

6. Report or escalate
   └── bugs.webkit.org or Apple Security
```

### 5.3 Patch Diffing

```bash
# Download two WebKit versions
git clone https://github.com/WebKit/WebKit old_version
git clone https://github.com/WebKit/WebKit new_version

# Diff security-relevant files
diff -r old_version/Source/JavaScriptCore/dfg \
        new_version/Source/JavaScriptCore/dfg

# Focus areas:
# - DFG speculation
# - Type inference
# - Bounds checking
# - Memory management
```

### 5.4 High-Value Hunting Targets

**JSC Components**:
```
Priority Files:
├── Source/JavaScriptCore/dfg/DFGSpeculativeJIT*.cpp
├── Source/JavaScriptCore/dfg/DFGAbstractInterpreter*.cpp
├── Source/JavaScriptCore/dfg/DFGClobberize.cpp
├── Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp
├── Source/JavaScriptCore/b3/B3ReduceStrength.cpp
└── Source/JavaScriptCore/wasm/WasmB3IRGenerator.cpp
```

**WebCore Components**:
```
Priority Files:
├── Source/WebCore/dom/ContainerNode.cpp
├── Source/WebCore/dom/Document.cpp
├── Source/WebCore/rendering/RenderLayer*.cpp
├── Source/WebCore/svg/*.cpp
├── Source/WebCore/css/parser/*.cpp
└── Source/WebCore/bindings/js/*.cpp
```

---

## Part 6: Apple Security Bounty (Official Categories)

> **Source**: https://security.apple.com/bounty/categories/

### 6.1 MAXIMUM VALUE TARGETS (Exploit Chains)

| Entry Point | End Point | Max Reward | Priority |
|-------------|-----------|------------|----------|
| **Network attack, NO user interaction** | **Kernel** | **$2,000,000** | 🔴 HUNT THIS |
| Network attack, NO user interaction | User space | $350,000 | 🟠 High |
| Network attack, user interaction | Kernel | $1,000,000 | 🔴 HUNT THIS |
| **Wireless proximity (Apple radio)** | **Application processor** | **$1,000,000** | 🔴 HUNT THIS |
| Unauthorized physical access | Sensitive user data | $500,000 | 🟠 High |
| **App sandbox escape** | **Kernel** | **$500,000** | 🔴 HUNT THIS |
| App sandbox escape | Sensitive user data | $100,000 | 🟡 Medium |
| **Browser attack (Safari)** | **Kernel** | **$1,000,000** | 🔴 HUNT THIS |
| **Browser attack (Safari)** | **WebContent sandbox escape** | **$300,000** | 🔴 HUNT THIS |
| Browser attack (Safari) | WebContent code execution | $10,000 | 🟢 Entry |

### 6.2 iCloud & Server-Side Targets

| Topic | Vulnerability Types | Max Reward |
|-------|---------------------|------------|
| **Unauthorized iCloud account data access** | Access iCloud data on Apple servers | **$1,000,000** |
| Remote Code Execution | Command injection, deserialization, XXE→RCE | $100,000 |
| Unrestricted file system/database | Unsandboxed XXE, SQL injection | $50,000 |
| Logic flaw bypassing security | IDOR, SSRF, account takeover, priv esc | $50,000 |
| Client/server code execution | XSS, CSRF, HTML injection | $40,000 |
| Sensitive data exposure | PII access via access control issues | $30,000 |
| Domain/subdomain takeover | DNS zone takeovers | $5,000 |

### 6.3 Private Cloud Compute (PCC) - NEW HIGH VALUE

| Attack Vector | Impact | Max Reward |
|---------------|--------|------------|
| **Remote attack on request data** | **Unsigned code exec with arbitrary entitlements** | **$1,000,000** |
| Remote attack on request data | Access to user request data outside trust boundary | $250,000 |
| Privileged network position | Access to request data outside trust boundary | $150,000 |
| Privileged network position | Unattested code execution | $100,000 |
| Deployment/config issues | Accidental data disclosure | $50,000 |

### 6.4 macOS-Specific Targets

| Target | Max Reward |
|--------|------------|
| Full Gatekeeper quarantine bypass (Safari download) | $100,000 |
| Gatekeeper bypass (limited interaction) | $10,000 |
| TCC Target Flag + App Sandbox escape | $10,000 |
| TCC Target Flag (unsandboxed) | $5,000 |
| TCC data access without Target Flag | $1,000 |
| Sandbox escape (macOS only) | $5,000 |

### 6.5 BONUS MULTIPLIERS (Stack These!)

| Condition | Bonus | Stacked Max |
|-----------|-------|-------------|
| Beta software (dev/public) | +50% | - |
| **Lockdown Mode bypass** | **+100%** | - |
| **Beta + Lockdown Mode** | **+150%** | **$5,000,000+** |
| Exceptional/novel research | Discretionary | Apple decides |
| Donate to qualifying cause | 2x reward | Ford Foundation eligible |

### 6.6 OPTIMAL HUNTING STRATEGY

```
TIER 1: Maximum Payout ($1M-$2M+)
├── Zero-click network → kernel chain
├── Safari → kernel full chain
├── Wireless proximity → AP
├── iCloud unauthorized access
└── PCC remote code execution

TIER 2: High Value ($300K-$500K)
├── App sandbox → kernel
├── Safari → sandbox escape
├── Physical → sensitive data
└── Network → user space

TIER 3: Foundation Building ($10K-$100K)
├── WebContent RCE
├── Server-side RCE
├── Gatekeeper bypass
└── Individual primitives for chaining
```

### 6.7 Report Quality Checklist

```
□ Clear vulnerability description
□ Root cause analysis with code references
□ Minimal, reliable proof-of-concept
□ All affected versions tested
□ Full impact assessment
□ Exploitation path documented
□ Suggested fix (shows understanding)
□ No unnecessary weaponization
□ Test on LATEST + BETA versions (for bonus)
□ Test with Lockdown Mode (for 2x bonus)
```

### 6.8 Submission Portal

- **URL**: https://developer.apple.com/security-bounty/
- **Categories Reference**: https://security.apple.com/bounty/categories/
- **Guidelines**: https://security.apple.com/bounty/guidelines/
- **Response time**: 1-4 weeks initial triage
- **Fix timeline**: 90 days typical
- **Payment**: After fix ships (can be months)

---

## Part 6B: PROFESSIONAL REPORT WRITING

> **Critical**: Reports with only basic PoC are capped at **50% of maximum payout**. Full exploitation = full payout.

### 6B.1 Apple's Official Requirements

From https://security.apple.com/bounty/guidelines/:

```
REQUIRED ELEMENTS:
├── Clear account of OBSERVED behavior
├── Clear account of EXPECTED behavior  
├── Security/privacy mechanism being bypassed
├── How an attacker could exploit this
├── Working exploit OR reliable proof-of-concept
└── Concise, numbered reproduction steps

FOR MAXIMUM PAYOUT:
├── Full exploit chain (not just PoC)
├── Compiled AND source versions
├── Everything needed to run the chain
├── For kernel bugs: Commpage Target Flag PoC
├── Crash logs and panic reports
└── Test on latest + beta versions
```

### 6B.2 Professional Report Template

```markdown
# [Vulnerability Type] in [Component] allows [Impact]

## Summary
[2-3 sentences: What is the bug, where is it, what can attacker do]

## Severity Assessment
- **CVSS 3.1 Score**: X.X (Critical/High/Medium/Low)
- **Vector**: [e.g., CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H]
- **Justification**: [Why this score - be specific]

## Affected Versions
- iOS: X.X.X - Y.Y.Y (tested on [specific versions])
- macOS: X.X.X - Y.Y.Y (tested on [specific versions])
- Safari: X.X.X
- Tested with Lockdown Mode: Yes/No

## Environment
- Device: [iPhone model / Mac model]
- OS Version: [exact build number]
- Safari/WebKit Version: [exact version]

## Technical Details

### Root Cause Analysis
[Detailed explanation of WHY the bug exists]
- Affected code path: [file:function:line if known]
- Bug class: [UAF/Type Confusion/Integer Overflow/etc.]
- Trigger condition: [What causes the vulnerable state]

### Vulnerability Details
[Technical explanation with code references if available]

## Steps to Reproduce

1. [Start from clean/default state]
2. [Navigate to specific location]
3. [Perform specific action]
4. [Include exact inputs/payloads]
5. [Describe observable result]
6. [Explain how to verify exploitation]

## Proof of Concept

### PoC Code
```[language]
// Minimal, complete, runnable code
// Well-commented explaining each step
```

### Attachments
- [ ] poc.html / poc.js (source)
- [ ] exploit.app (compiled, if applicable)
- [ ] crash_log.txt / panic.log
- [ ] screen_recording.mp4 (if helpful)
- [ ] traffic_capture.pcap (if network-based)

## Exploitation

### Attack Scenario
[Real-world attack narrative - how would this be used?]

### Exploitation Primitives Achieved
- [ ] Information leak (KASLR defeat)
- [ ] Arbitrary read
- [ ] Arbitrary write
- [ ] Code execution (renderer)
- [ ] Sandbox escape
- [ ] Kernel code execution
- [ ] Persistence

### Limitations
[Any conditions/limitations on exploitation]

## Impact

### Confidentiality Impact
[What data can be accessed?]

### Integrity Impact
[What can be modified?]

### Availability Impact
[Can this cause denial of service?]

### Real-World Scenarios
1. [Scenario 1: e.g., "Attacker sends malicious link via SMS..."]
2. [Scenario 2: e.g., "Compromised advertisement network..."]

## Suggested Remediation

[Specific fix suggestions showing you understand the root cause]

```c
// Example: Add bounds check
- memcpy(dst, src, user_controlled_size);
+ if (user_controlled_size > MAX_SIZE) return -EINVAL;
+ memcpy(dst, src, user_controlled_size);
```

## Timeline
- [Date]: Vulnerability discovered
- [Date]: Initial report submitted
- [Date]: [Updates as applicable]

## Credit
[Your name/handle as you want it in Apple's advisory]
```

### 6B.3 Report Quality Levels

```
TIER 1: Maximum Payout (100%)
├── Full working exploit chain
├── Source code + compiled binary
├── Detailed root cause analysis
├── Multiple affected versions tested
├── Lockdown Mode tested
├── Beta versions tested
├── Crash logs included
├── Video demonstration
└── Fix suggestion with code

TIER 2: Reduced Payout (50%)
├── Basic proof of concept only
├── Limited version testing
├── Minimal technical details
└── No fix suggestion

TIER 3: Likely Rejection
├── Theoretical bug only
├── No working PoC
├── Cannot reproduce reliably
├── Out of scope
└── Duplicate
```

### 6B.4 Common Rejection Reasons (Avoid These)

```
REJECTED: No Reproduction
├── Missing steps
├── Environment-specific without noting it
├── Requires specific timing without explaining
└── Fix: Test on clean device, document EVERYTHING

REJECTED: No Demonstrated Impact
├── Crash-only without exploitation
├── "Could potentially lead to..." without proof
├── Theoretical attack chain
└── Fix: Show actual exploitation, not theory

REJECTED: Duplicate
├── Known issue already reported
├── Fix: Search CVEs, check Apple security notes first
└── Fix: Check if recently patched

REJECTED: Out of Scope
├── Third-party component
├── Requires physical access when not allowed
├── Social engineering required
└── Fix: Read scope carefully

REJECTED: Poor Quality
├── AI-generated verbose descriptions (Apple specifically warns against this)
├── Missing technical depth
├── Screenshots of tools without explanation
└── Fix: Be concise, technical, specific
```

### 6B.5 Report Writing Tips

```
DO:
✓ Be concise - triagers read hundreds of reports
✓ Lead with impact - what's the worst case?
✓ Use numbered steps - easy to follow
✓ Include raw requests/responses, not just screenshots
✓ Show the vulnerable code if you found it
✓ Test on LATEST versions (shows it's not already fixed)
✓ Test on BETA (gets +50% bonus)
✓ Test with Lockdown Mode (gets +100% bonus)
✓ Suggest a specific fix (shows understanding)
✓ Respond promptly to follow-up questions

DON'T:
✗ Write walls of text - be direct
✗ Use only automated scanner output
✗ Submit without testing reproduction
✗ Exaggerate severity - be honest
✗ Include unnecessary personal info
✗ Submit partial chains expecting full payout
✗ Use AI to generate verbose descriptions (Apple flags this)
✗ Delay responding to questions (they may close)
```

### 6B.6 Attachments Checklist

```
For WebKit bugs:
├── poc.html (minimal trigger)
├── exploit.html (full chain if applicable)
├── crash_log.txt (from Console.app)
├── README.txt (setup instructions)
└── video.mp4 (optional but helpful)

For Kernel bugs:
├── exploit.c / exploit.swift (source)
├── exploit (compiled binary)
├── target_flag_poc (for Commpage)
├── panic.log (from /Library/Logs/DiagnosticReports)
├── kernel_core (if captured)
└── README.txt

For Full Chains:
├── stage1/ (initial entry)
├── stage2/ (sandbox escape)
├── stage3/ (kernel)
├── run.sh (automated runner)
├── requirements.txt
├── README.md (full documentation)
└── All logs and crash reports

Zip everything: report_[CVE-or-short-name].zip (< 500MB)
```

### 6B.7 Example Report Titles (Good vs Bad)

```
BAD (vague, unhelpful):
✗ "Security bug in Safari"
✗ "Crash found"
✗ "Memory corruption"
✗ "WebKit vulnerability"

GOOD (specific, impact-focused):
✓ "Type Confusion in JSC DFG JIT via Array.prototype.sort callback leads to RCE"
✓ "Use-After-Free in WebCore::RenderLayer::repaintBlockSelectionGaps enables sandbox escape"
✓ "Integer Overflow in IOSurface::createSurface allows kernel memory corruption"
✓ "Zero-click RCE via malformed HEIC image in iMessage (ImageIO heap overflow)"
```

---

## Part 7: Essential Resources

### 7.1 Primary Sources

```yaml
Apple:
  - Security Releases: https://support.apple.com/en-us/100100
  - WebKit Security: https://webkit.org/security/
  - Bounty Portal: https://developer.apple.com/security-bounty/
  
CVE Databases:
  - NVD: https://nvd.nist.gov/
  - CISA KEV: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
  - WebKitGTK: https://webkitgtk.org/security/
  
Research:
  - Project Zero: https://projectzero.google/
  - Kaspersky Securelist: https://securelist.com/
  - Citizen Lab: https://citizenlab.ca/
```

### 7.2 Key Researchers to Follow

```yaml
Samuel Groß (saelo):
  focus: JSC, Fuzzilli
  profiles: 
    - https://saelo.github.io/
    - https://twitter.com/5aelo
    
Brandon Azad:
  focus: XNU kernel
  profile: https://bazad.github.io/
  
Ian Beer:
  focus: iOS kernel, zero-click
  org: Google Project Zero
  
Linus Henze:
  focus: iOS full chains
  notable: Fugu14, regex exploit
  
lokihardt:
  focus: Browser exploitation
  notable: Multiple Pwn2Own wins
```

### 7.3 Must-Read Papers & Talks

```yaml
JSC Exploitation:
  - "Attacking JavaScript Engines" (Phrack, saelo)
  - "JITSploitation I-III" (Project Zero)
  - "Thinking Outside the JIT Compiler" (Black Hat EU 2019)

iOS Kernel:
  - "A Survey of Recent iOS Kernel Exploits" (Project Zero 2020)
  - "Exception-oriented Exploitation" (Project Zero 2017)
  - "Attacking the XNU Kernel" (Black Hat EU 2015)

Full Chains:
  - "Operation Triangulation" (Kaspersky 37C3)
  - "Pwn2Own 2020 Safari Chain" (KAIST)
  - "FORCEDENTRY Technical Analysis" (Citizen Lab)
```

---

## Part 8: Quick Reference Cards

### 8.1 JSC Type Confusion Indicators

```javascript
// Pattern: Callback during JIT compilation
let arr = [1.1, 2.2, 3.3];
arr.length = {
  valueOf() {
    // Mutate during length access
    arr[0] = {};  // Type change!
    return 3;
  }
};

// Pattern: Prototype pollution in hot path
Object.prototype.x = { /* trigger */ };

// Pattern: Regex lastIndex side effect
let re = /./g;
re.lastIndex = {
  valueOf() {
    // Code runs during "side-effect-free" match
  }
};
```

### 8.2 Kernel Exploit Primitives

```
KASLR Defeat:
├── Info leak CVE → kernel slide
├── Timing side channel
└── Hardware side channel (Spectre)

Arbitrary R/W:
├── Fake kernel task port
├── Corrupted vm_map_copy
├── IOKit shared memory
└── Physical memory mapping

Code Execution:
├── ROP/JOP chain
├── PAC bypass + call primitive
└── Patch kernel text (pre-KTRR)
```

### 8.3 Sandbox Escape Checklist

```
From WebContent Process:
□ Check IPC handlers in GPU process
□ Audit XPC service entitlements
□ Review IOKit user client access
□ Analyze shared memory mappings
□ Test Mach port operations

From App Sandbox:
□ Check launchd service access
□ Audit file system escapes
□ Review entitled daemon access
□ Test kernel driver reach
```

---

## Usage

When hunting Apple WebKit/kernel vulnerabilities:

1. **Start with attack surface mapping** - Use Part 1
2. **Check known CVEs for variants** - Use Part 2
3. **Understand kernel targets** - Use Part 3
4. **Study full chains** - Use Part 4
5. **Set up fuzzing** - Use Part 5
6. **Prepare bounty submission** - Use Part 6
7. **Dive into resources** - Use Part 7
8. **Quick pattern matching** - Use Part 8

**Remember**: This skill is for defensive research and authorized testing only. Always follow responsible disclosure practices.

---

## Part 9: Timing, Crypto and Kernel Zero-Day Intel (public reports, added 2026-12-16)

> Source: web search of public news and research pages. Items marked [UNVERIFIED] came from secondary outlets or search snippets only. Confirm each against Apple's advisory, NVD or the original paper before citing it in a report.

### 9.1 Kernel (XNU) zero-days exploited in the wild

```yaml
CVE-2021-30869:
  component: XNU
  type: Type confusion
  note: Reported by Google; chained with an N-day WebKit RCE
CVE-2023-32434:
  component: XNU virtual memory
  type: Integer overflow
  chain: Operation Triangulation
  primitive: Arbitrary kernel read/write
CVE-2023-42824:
  component: XNU
  type: Privilege escalation
  note: Reported as the 17th exploited Apple zero-day of 2023
CVE-2025-24201:
  note: WebKit zero-day used to open the door, followed by a kernel bug  [UNVERIFIED on kernel half; check Apple advisory]
```

Hunting lesson: Safari-to-kernel chains pair a WebKit bug with an XNU bug (vm_map integer overflow, type confusion). Variant-analyse every XNU VM and Mach IPC patch.

### 9.2 Timing and microarchitectural side channels (Apple silicon)

| Attack | Year | Mechanism | Affected | Browser relevance |
|--------|------|-----------|----------|-------------------|
| GoFetch | 2024 | Data memory-dependent prefetcher (DMP) breaks constant-time crypto | M1, M2, M3 | Key extraction; DMP cannot be disabled on M1/M2, can on M3 |
| SLAP | 2025 | Load Address Predictor speculation | M2, A15 and similar | Safari and Chrome data theft, no malware needed |
| FLOP | 2025 | Load Value Predictor speculation | M3, M4, A17 (sources disagree on exact list) | Safari and Chrome data theft |

Open questions to test: whether Apple shipped mitigations for SLAP/FLOP, and whether Safari's timer-precision limits still stop them. Our iPad (M2, iPadOS 27.2.1) is in SLAP scope. Note SharedArrayBuffer is disabled in this Safari build, which removes the high-resolution counter that these attacks usually use.

Bounty note: a pure hardware side channel with a working browser data-leak PoC is a different report class from a JSC memory bug. Report with a measured leak rate, not theory.

### 9.3 Crypto-related

- CVE-2016-4711: CoreCrypto leaked cleartext when the same buffer was used for input and output (old, fixed in iOS 10). Pattern: buffer-aliasing in crypto APIs.
- CVE-2026-86950 [UNVERIFIED, from a search snippet]: CoreGraphics memory corruption fixed in iOS 26.7.1, said to be exploited in targeted attacks; a security firm discussed wallet-theft links but did not prove attribution.
- No recent corecrypto-specific CVE was found. Hunting angle: constant-time violations, DMP-sensitive code paths, buffer aliasing, PRNG state handling across threads.

### 9.4 Next hunting actions

1. Pull Apple security notes for XNU entries 2023-2026 and diff the fixes for variants.
2. Check whether SLAP/FLOP style timing works from Safari on the M2 iPad with performance.now() resolution limits.
3. Audit corecrypto for constant-time assumptions that DMP breaks.

---

## Part 10: JSC/WebKit 2025–2026 Report Intel, Round 2 (added 2026-12-16)

Sources: red.anthropic.com CVD, ZDI advisories, qriousec, oss-security, Starlabs wkmon, Apple Safari 26.x notes, WebKit Bugzilla.
Honesty note: about 40 distinct items reviewed this round, not 1000. Apple advisories are mostly generic one-liners, so root causes below are only as good as the cited source. [UNVERIFIED] = author's own claim, not reproduced.

### 10.1 Bugs with real root-cause detail (best variant-analysis seeds)

| Ref | Class | Root cause | Variant idea |
|---|---|---|---|
| ANT-2026-K6DHGAYS (fixed 2026-05-30, public 2026-08-17) | FTL heap OOB r/w, `FTLOperations.cpp:95` `operationPopulateObjectInOSR` | Allocation sinking defers `PhantomNewArrayWithButterfly` materialization to OSR exit. If `haveABadTime()` fires between Materialize and Populate, butterfly is Contiguous but populated via ArrayStorage path, so `putDirectIndex` overflows. Upstream regression: `JSTests/stress/ftl-osr-exit-phantom-new-array-with-butterfly-having-a-bad-time.js` | Other phantom/sunk allocations (`PhantomNewObject`, `PhantomCreateRest`, `PhantomSpread`, `PhantomNewArrayBuffer`) with a bad-time or structure-watchpoint trigger between materialize and populate |
| WebKit Bug 312664 (Apr 2026) | DFG sinking, holes in sunk double arrays | Hole read gives NaN-boxed value rather than `undefined`; write-barrier check uses compile-time indexing type, so no barrier after type change | `new Array(n)` with doubles in a hot loop; compare interpreter vs FTL output |
| ZDI-26-057 / CVE-2025-46298 | FTL new-array materialization type confusion (CVSS 8.8) | Details not public | Same family as the K6DHGAYS area |
| ZDI-26-610 / CVE-2026-64715 | B3 ReduceStrength, labelled UAF (Aug 2026) | "No existence validation before operating on object" | Audit `B3ReduceStrength.cpp` for a Value replaced or removed mid-pass |
| ZDI-25-1126 / CVE-2025-43501 | JSC HashTable expansion integer overflow | Overflow before the write | Audit capacity math in JS Map/Set/WeakMap rehash and `HashTable::expand` |
| qriousec jsc-uninit (Jan 2024) | Uninit read, `JSArray::fastToReversed` | `Butterfly::optimalContiguousVectorLength` rounds vector length up, only `length` slots are initialised, so the tail holds stale heap data | Check the same tail-init gap in `toSorted`, `toSpliced`, `with`, `flat`, `slice` and `concat` fast paths. Public repro: `[-1n].toReversed()[2]` |
| Starlabs CVE-2026-43658 | Wasm UAF in callsite repatching | Callee freed by compiler thread mid-repatch (analysis partly inferred) | Concurrent tier-up vs. instance teardown |
| Starlabs CVE-2026-28947 | `JSWebAssemblyInstance` destructor ordering UAF | Destruction order shows up as a GC-time crash | GC timing, no heap shaping needed |
| Starlabs CVE-2026-43712 | Wasm Global/Table `TypeDefinition` outlives module | GC timing | Wasm GC types vs. module lifetime |
| Starlabs CVE-2026-43716 | Resizable ArrayBuffer after Wasm.Memory GC | Regression test covers resize after the Memory is collected | Resizable buffers combined with Wasm memory.grow |
| oss-security 2025-12-26 (iOS 26.2) [UNVERIFIED] | Claimed 32-bit wrap in `index*elementSize` vs Gigacage | Author's own reasoning. The PoC offset (0xFFFFFFFE) is far beyond the 1024-byte buffer, so it most likely throws RangeError. Treat as probably not a bug | Only worth a check against the Wasm `offset=` plus wrapping i32.add path |

### 10.2 What the 2025–2026 data says about where bugs are
- JIT bugs cluster in FTL/DFG object allocation sinking, OSR exit materialization, and B3 strength reduction. Patch cadence is roughly monthly.
- Wasm lifetime and teardown (GC, compiler threads, Memory/Table/Global) is the second cluster. These crash easily, but they are timing-driven and hard to make reliable.
- Anthropic-credited finds (ANT-2026-*, CVE-2026-64757, CVE-2026-28907/28958) show AI-assisted code audit now finds JSC bugs. Source-diff and patch review is the productive method. Black-box JS probing on-device is not.
- Kernel/GPU: DarkSword stage CVEs (CVE-2025-43510 COW bypass, CVE-2025-43520 VFS race), CVE-2025-24118 (SMR cred race, macOS), CVE-2026-28969 (IOTimeSyncFamily UAF race), XNU AIO kevent double-free (fixed iOS 26.3, CVE ID unconfirmed), ANGLE OOB writes (CVE-2025-6558, CVE-2026-14397 are Chromium-side), CVE-2026-28859 (GPU process memory, secondary source).
- Pwn2Own: no 2025/2026 Safari writeups found. The best public ZDI Safari writeups are 2017–2019 (older patterns, mostly mitigated).

### 10.3 Consequences for this device (iPadOS 27.2.1, M2)
- Everything above was fixed in builds before 27.2.1. They are variant seeds, not live bugs.
- A bounty-eligible find needs a *new* bug in current WebKit. Fastest path is a local jsc build from current WebKit source plus Fuzzilli and targeted stress tests derived from 10.1, then confirm any crash on the device.
- On-device probing over Web Inspector hangs under heavy JIT loops. Do JIT-heavy work in a local jsc build and only confirm on the iPad.

### 10.4 Next actions
1. Build current WebKit jsc locally (`Tools/Scripts/build-jsc --jsc-only --release`). Write tests for the 10.1 variant ideas, run with `--useConcurrentJIT=false --thresholdForFTLOptimizeAfterWarmUp=...` and `--validateGraph=true`.
2. Grep the tail-init pattern across `ArrayPrototype.cpp` fast paths.
3. Read `DFGObjectAllocationSinkingPhase.cpp` and `FTLOperations.cpp` against the K6DHGAYS fix commit `eba64ef44de395091d66bdfdf1c2b1f0f4983c56`.

---

## Part 11: Web/API Zero-Day & CVE Intel, 2026 (added 2026-12-16)

Coverage honesty: 10 parallel searches, ~150 result links surfaced, ~35 distinct bugs/techniques with usable detail. NOT 3000 documents. Most sources are secondary (vendor blogs, aggregators); verify against NVD/vendor advisory before citing. [UNVERIFIED] = single weak source.
Relevance to Apple: web/API bugs apply to Apple's server-side scope (iCloud, apple.com, Sign in with Apple, PCC). Payouts: RCE up to $100K, iCloud unauthorized data access up to $1M, logic/IDOR/SSRF/ATO $50K, XSS/CSRF $40K, data exposure $30K.

### 11.1 Auth / OAuth / OIDC / JWT (highest relevance: Sign in with Apple is OIDC)
| Ref | Pattern | Test idea |
|---|---|---|
| Authlib CVE-2026-27962 / 28802 / 28498 | JWK header injection; `alg:none`; fail-open ID-token hash check | Does the verifier accept attacker-supplied JWK/`jku`, `alg:none`, or a missing `at_hash`/`c_hash`? |
| WSO2 CVE-2026-5430 | Tokens signed with algorithms outside the configured set accepted | Algorithm-confusion (RS256 to HS256 with the public key) |
| WP Azure AD SSO CVE-2026-2628 | id_token signature not verified; flow confusion | Replace id_token with an unsigned or self-signed one |
| OpenOLAT CVE-2026-31946 | Forged JWT in the OIDC implicit flow | Implicit-flow endpoints that skip signature verification |
| AshAuthentication CVE-2026-49757 | Account linked by email, not `iss`+`sub` | Register at the IdP with the victim's email, then log in |
| Keycloak CVE-2026-14781; Budibase | `email_verified` mishandled or ignored | Unverified-email claim = account takeover |
| n8n CVE-2026-59208 (WorkOS summary) | `sub` matched across tenants, no issuer check | Cross-tenant subject collision |
| miniOrange CVE-2026-57807 | Alternate OAuth path triggers password recovery for any account | Hunt side endpoints that bypass the main auth flow |
| Pocket ID CVE-2026-43983 | Refresh token works after revocation/disable | Revocation not enforced on refresh |
| RabbitMQ CVE-2026-5721 | Legacy management endpoint returns OAuth client secret unauthenticated | Old/undocumented endpoints leaking secrets |
| Rocket.Chat (HackerOne, Jul 2026) | SAML XML Signature Wrapping auth bypass | XSW against any SAML SP |

### 11.2 API authorization
- BOLA/IDOR dominates real findings: 107 fully-classified HackerOne IDOR reports (2021–2026) in a May 2026 arXiv study; action-level BOLA (modifying another user's objects) was the largest class. Sources disagree on exact percentages. [verify in the paper]
- OWASP API Top 10: 2023 edition still current (BOLA #1). Web Top 10 2026 adds supply-chain failures. Treat both as unverified until checked on owasp.org.
- Test method: two accounts; replay every state-changing request with the other account's object IDs; test ID in path, body, header, GraphQL variables, and batched ops.

### 11.3 GraphQL
- Parse Server CVE-2026-30854: introspection limit bypass via nested inline fragments (CWE-863).
- Hot Chocolate CVE-2026-40324: parser stack overflow DoS with ~40 KB doc (DoS only).
- Pattern: guards on query root not applied to nested resolvers/aliases (Hasura CVE-2022-46792, wasmCloud CVE-2023-26489).
- Pattern [UNVERIFIED]: introspection blocked only for `application/json` POST, but allowed via GET or `x-www-form-urlencoded`.
- Taskcluster (Mozilla, Aug 2026, $12,000): unauthenticated RCE via GraphQL filter argument. [Telegram mirror, verify on HackerOne]

### 11.4 Deserialization / RCE (exploited or critical in 2026)
- KnowledgeDeliver CVE-2026-5426: hardcoded ASP.NET machineKey to ViewState deserialization RCE; exploited as zero-day (Mandiant).
- PTC Windchill (CISA KEV, Jun 2026): deserialization RCE. Idunno.AntiCsrf: unauth RCE, exploited.
- Qwik CVE-2026-27971: unauth RCE via RPC deserialization (CVSS 9.8). FOSSBilling CVE-2026-28496: auth bypass + Twig SSTI to pre-auth RCE.
- 2025 carry-overs: SharePoint CVE-2025-53770/53771, React Server Components CVE-2025-55182.
- CISA KEV 2026 additions include Drupal (core), Magento Cache Warmer, Langflow, SolarWinds WHD (likely zero-day since Dec 2025).

### 11.5 SSRF / request smuggling
- LMDeploy CVE-2026-33626: URL fetcher with no private-IP check; attackers hit AWS IMDS within ~13h of disclosure. Test every "fetch this URL / image / webhook / import" feature for 169.254.169.254, redirects, DNS rebinding.
- Craft CMS CVE-2026-25494: SSRF to AWS metadata via hex-encoded address trick.
- Pingora CVE-2026-2833/2835/2836: HTTP/1.x request smuggling and cache poisoning (Cloudflare, Mar 2026).

### 11.6 Research themes (PortSwigger 2025 list is secondary-sourced)
Parser differentials, cache poisoning, Unicode normalization, ORM leakage, side channels, error-based injection; ETag length leak; cross-site WebSocket hijacking. Official list: portswigger.net/research/top-10-web-hacking-techniques-of-2025.

### 11.7 Apple web scope notes
- No 2025–2026 public iCloud IDOR/SSRF writeups found. The best public reference is still Sam Curry et al., "We Hacked Apple for 3 Months" (2020; 55 bugs, 11 critical, $288,500; wormable stored XSS, SSRF).
- Only test assets in Apple's published bounty scope, with accounts you own. Read the rules first.
- Highest-yield transfers: OIDC/Sign-in-with-Apple validation gaps (11.1), IDOR on object IDs (11.2), URL-fetch features (11.5).

---

## Part 12: Crypto-Based + API-Based Intel, Round 2 (added 2026-12-16)

Coverage honesty: 16 parallel searches, ~230 result links, ~45 items with usable detail. NOT 5000 documents. Many sources are aggregators/blogs; verify vs NVD/vendor advisory. Some CVE IDs in aggregators have malformed formats (e.g. 6-digit 2026 IDs): treat as [UNVERIFIED].

### 12.1 Crypto library bugs (2026)
| Ref | Class | Note |
|---|---|---|
| OpenSSL CVE-2026-54872 (Sep 2026) | ECDSA timing side channel, non-constant-time BIGNUM padding of secret scalar on generic-curve path | Affects Brainpool/generic prime curves; NOT P-256/384/521 or FIPS. Many signatures + lattice/HNP recovers key |
| OpenSSL CVE-2026-31790 (Apr 2026) | RSA KEM exposes uninitialised memory | Affects 3.0 and 3.3–3.6 incl. FIPS; BoringSSL not affected (post-fork) |
| OpenSSL CVE-2026-34182 / BoringSSL adv. CVE-2026-45447 | CMS AuthEnvelopedData forged-message input validation; PKCS7_verify() heap UAF (high) | Parsers (CMS/PKCS7) are the bug-dense part of crypto libs |
| wolfSSL CVE-2026-8720 | HMAC-BLAKE2 ignores message when key > block size | Fixed 5.9.2 |
| wolfSSL CVE-2026-6331 | Zero-length / truncated HMAC tag accepted in EVP_DigestVerifyFinal | Classic "length not enforced" verify bug |
| Mbed TLS CVE-2026-25835 | PRNG seed misuse (before 3.6.6) | |
| CVE-2024-1544 (wolfSSL) | ECDSA nonce bias from truncation/reduction control-flow leak | ~15-bit bias on SECP160R1; lattice-recoverable |
| arXiv 2602.01491 (Feb 2026) | Sleep-induced power spikes leak 20 nonce bits | RustCrypto, BearSSL, GoCrypto on ARM/RISC-V; bypasses constant-time+masking [physical access] |
| Trail of Bits `elliptic` (JS) Nov 2025 | Missing bounds/length checks in ECDSA verify | Wycheproof vectors found it; one bug unfixed after 90 days |
| ToB reviews 2026: Anza BLS, NEAR robust ECDSA, BSV TS-SDK | Rogue-key (no PoP), missing length check, no low-s enforcement; 27 issues in BSV | |

Padding oracles: ePrint 2026/2414 "Reverse-Bleichenbacher" (far fewer queries when secret is a fraction of plaintext, e.g. TLS PMS); ePrint 2026/2901 bit-by-bit oracle; Marvin and "9 Lives of Bleichenbacher's CAT" remain relevant. CVE-2026-42768 generic Bleichenbacher oracle (affected product not confirmed). Test any server still allowing RSA key exchange or PKCS#1 v1.5 decrypt.

Post-quantum: no 2026-assigned ML-KEM CVE found; KyberSlash (CVE-2024-37880, Clang-dependent timing) and 2026 EM/power single-trace papers (ePrint 2026/2137, 2026/1851). Compiler-introduced timing leaks (division/branches) are the practical software angle.

### 12.2 Apple crypto surface
- No CVE naming corecrypto, CryptoKit or Secure Enclave found for 2025–2026 (check Apple security notes by component name).
- **swift-crypto (Apple, open source, auditable on Linux):** CVE-2026-28815 (X-Wing HPKE decapsulation accepts ciphertext without enforcing fixed length, memory-safety, Apr 2026) and CVE-2026-43823 (double-free in public-key handling, CVSS 7.5, fixed 4.5.1). Strong sibling-hunting target: other HPKE/KEM decaps and key-import paths (length checks, ownership).
- iMessage PQ3 / Advanced Data Protection: no independent flaw found; Apple's design is additive (must break classical + PQ). Last public iMessage crypto flaw: Green et al. 2016.
- **Sign in with Apple 2020 ($100,000, Bhavuk Jain):** Apple's token endpoint issued a signed JWT for an email without checking the requester was the authenticated account, so third-party account takeover. Template for 11.1: always test "is the token bound to the authenticated principal".

### 12.3 Passkeys / WebAuthn (2026)
- SpecterOps "Pass-the-Passkey" (Black Hat 2026): signed assertions logged by Windows (CVE-2026-34348) + Entra reusing assertions (JWT used as challenge instead of random nonce); Microsoft mitigated Jul 2026.
- Unit 42 synced-passkey attack (Google Password Manager); SquareX malicious-extension/XSS WebAuthn hijack; BleepingComputer: 39 documented passkey compromise methods (mostly endpoint/impl, not FIDO2 crypto).
- Test: challenge randomness and single-use, origin/rpId checks, assertion replay, counter handling.

### 12.4 Real World Crypto 2026 / research
- TEE.fail (RWC 2026): DDR interposition recovers keys from AMD/Intel TEEs with hobbyist hardware. Relevant to PCC-style trust assumptions.
- RWC 2026: 27 attacks across Bitwarden, LastPass, Dashlane, plus key-leak and vault-failure talks.
- cr.yp.to 2026-06: ML-DSA implementation bugs ("non-conformant signatures" in another library).

### 12.5 API-based (additional)
- **Hardcoded keys in mobile apps:** 42.5% of 5,000 Play apps had hardcoded secrets; >156,000 iOS apps leaked ~815,000 secrets (Cybernews, vendor figure); LLM-key study (arXiv 2606.12212): JWT token leakage 48%, unauthenticated backend proxy 33%, plaintext key 19%. Google Maps keys gained Gemini privileges after API enablement (CloudSEK). Test: extract keys from IPA/APK, check scope and whether new APIs got enabled on the same project.
- **TLS validation in apps:** Joyland AI (accepts any cert), OpenClaw iOS (pins not enforced in Control UI WebViews), Xiaomi FDS SDK CVE-2026-26214 (hostname verification off despite pinning), TP-Link apps CVE-2025-9293, ICRTouch (no pinning). Test WebViews and SDKs separately from the main networking stack.
- **Mass assignment / BOPLA:** 25 of 100 REST APIs prone (2024 arXiv); chain pattern: extra JSON key (role/email/verified) + missing re-auth on email change = ATO.
- **Race conditions:** limit-overrun is the most common bounty race class; single-packet attack (Kettle 2023). 2026 real cases: Parse Server single-use MFA recovery code bypass via concurrent requests; Wazuh API brute-force protection bypass via race in attempt tracking; HackerOne race in OAuth2 implementations ($2,500). Confirm only if >=3/3 reruns on fresh state show duplicate writes.
- **Rate-limit bypass:** `X-Forwarded-For` header spoofing (Snapchat report, $0 = low value alone).
- **MCP/AI-agent APIs (2026):** ~30–40 CVEs in 60 days (secondary count): command injection dominant (aws-mcp-server CVE-2026-5058, CVSS 9.8), unauthenticated install endpoint bound to 0.0.0.0 (MCPJam CVE-2026-23744), STDIO design flaw to RCE (CSA/OX), Anthropic mcp-server-git CVE-2025-68143/68144/68145, LiteLLM CVE-2026-30623. IDs conflict across sources; verify.

### 12.6 Concrete leads for this user's setup (Linux + iPad, no Mac)
1. Audit **swift-crypto** source (HPKE/X-Wing decaps, key import/export, public-key ownership) for siblings of CVE-2026-28815 / 43823. Open source, buildable on Linux, ASan/fuzz-friendly. Confirm Apple bounty scope before investing.
2. OIDC/Sign-in-with-Apple-style token binding checks (11.1 + 12.2) on assets in Apple's published scope only.
3. TLS/ATS/pinning gaps in third-party iOS apps are NOT Apple bounty (third-party), report to the vendor's program instead.
