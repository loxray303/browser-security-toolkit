# Browser Security Toolkit: Bug Bounty, Pentest and SOC Teams

A team handbook covering 58 browser extensions for **Chromium** and **Firefox**, with usage, governance, policy and reporting standards.

| Field | Value |
|---|---|
| Version | 2.0 |
| Last updated | 28 December 2026 |
| Owner | [Name or team] |
| Review cycle | Every 3 months |
| Audience | Bug bounty hunters, pentesters, AppSec, SOC and IT teams |
| Chromium browsers | Chrome, Edge, Brave, Opera and Vivaldi |

> **Authorised use only.** Test only systems you own or that are in scope of a program that permits testing. Follow the program's rules on automation, rate limits and test accounts.

## Contents

**Part A: Tools and testing**

1. [Core toolkit](#1-core-toolkit)
2. [Setup](#2-setup)
3. [Reconnaissance](#3-reconnaissance)
4. [Information disclosure](#4-information-disclosure)
5. [Request and application testing](#5-request-and-application-testing)
6. [XSS, access control and API testing](#6-xss-access-control-and-api-testing)
7. [OSINT and evidence](#7-osint-and-evidence)
8. [Privacy and productivity](#8-privacy-and-productivity)
9. [Extensions to avoid](#9-extensions-to-avoid)
10. [Testing workflow](#10-testing-workflow)
11. [Confirming a finding](#11-confirming-a-finding)
12. [Report template](#12-report-template)
13. [Extension safety checklist](#13-extension-safety-checklist)

**Part B: Team operations**

14. [SOC and team extensions](#14-soc-and-team-extensions)
15. [Toolkits by role](#15-toolkits-by-role)
16. [OWASP WSTG coverage](#16-owasp-wstg-coverage)
17. [Extension approval process](#17-extension-approval-process)
18. [Browser policy examples](#18-browser-policy-examples)
19. [Data handling rules](#19-data-handling-rules)
20. [Vulnerability priority and SLA](#20-vulnerability-priority-and-sla)
21. [Malicious extension response](#21-malicious-extension-response)
22. [Engagement checklist](#22-engagement-checklist)
23. [Team metrics](#23-team-metrics)
24. [Templates](#24-templates)

---

# Part A: Tools and testing

## 1. Core toolkit

| Goal | Chromium | Firefox |
|---|---|---|
| Intercept traffic | FoxyProxy | FoxyProxy |
| Identify technology and hosting | Wappalyzer, Shodan | Wappalyzer, Shodan |
| Find exposed data | TruffleHog, DotGit | TruffleHog, DotGit |
| Edit sessions | Cookie-Editor | Cookie-Editor |
| Test with two accounts | Two browser profiles | PwnFox, Multi-Account Containers |
| Test for DOM XSS | DOM Invader in Burp's browser | DOM Invader in Burp's browser |

**Recommended:** use Firefox for access control testing and Burp's built-in Chromium browser for DOM XSS testing.

## 2. Setup

1. Create a separate browser profile used only for testing.
   - Chromium: click the profile icon, then add a new profile.
   - Firefox: open `about:profiles`, then create a new profile.
2. Install the core toolkit.
   - Edge and Opera may ask you to allow extensions from the Chrome Web Store.
3. In FoxyProxy, add a proxy with host `127.0.0.1` and port `8080`.
4. With the proxy on, open `http://burpsuite` and download the Burp CA certificate.
   - Chromium: import it in the browser or system certificate settings.
   - Firefox: import it in **Settings > Privacy & Security > Certificates**.
5. Set the program's scope in Burp before you start browsing.
6. Create at least two test accounts, if the program allows it.

## 3. Reconnaissance

| Extension | How to use it | Chromium | Firefox |
|---|---|---|---|
| **Wappalyzer** | Note the CMS, frameworks and versions, then check them for known vulnerabilities. | [Install](https://chromewebstore.google.com/detail/wappalyzer-technology-pro/gppongmhjkpfnbhagpmjfkannfbllamg) | [Install](https://addons.mozilla.org/firefox/addon/wappalyzer/) |
| **Shodan** | Review the IP, open ports and services for unexpected exposure. | [Install](https://chromewebstore.google.com/detail/shodan/jjalcfnidlmpjhdfepjhjbhnhkbgleap) | [Install](https://addons.mozilla.org/firefox/addon/shodan-addon/) |
| **Wayback Machine** | Look for removed pages, old parameters and old JS files. | [Install](https://chromewebstore.google.com/detail/wayback-machine/fpnmgdkabkmnadcjpehmlllkndpkmiak) | [Install](https://addons.mozilla.org/firefox/addon/wayback-machine_new/) |
| **IP Address and Domain Information** | Check WHOIS, ASN and hosting to confirm who owns an asset. | [Install](https://chromewebstore.google.com/detail/ip-address-and-domain-inf/lhgkegeccnckoiliokondpaaalbhafoa) | Use Shodan or Mitaka |
| **Link Gopher** | Export the links on a page and add them to your URL list. | [Install](https://chromewebstore.google.com/detail/link-gopher/bpjdkodgnbfalgghnbeggfbfjpcfamkf) | [Install](https://addons.mozilla.org/firefox/addon/link-gopher/) |
| **EndPointer** | Collect endpoints, then review each one in Burp. | [Install](https://chromewebstore.google.com/detail/endpointer/ppliilneafplhagjhhphcjmjdmbjagcp) | Use FindSomething or rep+ |
| **Open Multiple URLs** | Open live subdomains in groups of 10 to 20. | [Install](https://chromewebstore.google.com/detail/open-multiple-urls/oifijhaokejakekmnjmphonojcfkpbbh) | [Install](https://addons.mozilla.org/firefox/addon/open-multiple-urls/) |
| **YesWeHack VDP Finder** | Check whether a site has a vulnerability disclosure program. | [Install](https://chromewebstore.google.com/detail/yeswehack-vdp-finder/jnknjejacdkpnaacfgolbmdohkhpphjb) | [Install](https://addons.mozilla.org/firefox/addon/yeswehack-vdp-finder) |

## 4. Information disclosure

| Extension | How to use it | Chromium | Firefox |
|---|---|---|---|
| **TruffleHog** | Browse the target and check each alert. Many keys are public by design. | [Install](https://chrome.google.com/webstore/detail/trufflehog/bafhdnhjnlcdbjcdcnafhdcphhnfnhjc) | [Install](https://addons.mozilla.org/firefox/addon/trufflehog/) |
| **DotGit** | Open `/.git/HEAD` to confirm an alert. | [Install](https://chromewebstore.google.com/detail/dotgit/pampamgoihgcedonnphgehgondkhikel) | [Install](https://addons.mozilla.org/firefox/addon/dotgit/) |
| **FindSomething** | Look for paths, tokens and internal domains in source and JS files. | [Install](https://chromewebstore.google.com/detail/findsomething/kfhniponecokdefffkpagipffdefeldb) | [Install](https://addons.mozilla.org/firefox/addon/findsomething/) |
| **S3BucketList** | Browse the site, then check the permissions of buckets it owns. | [Install](https://chromewebstore.google.com/detail/s3bucketlist/anngjobjhcbancaaogmlcffohpmcniki) | [Install](https://addons.mozilla.org/firefox/addon/s3bucketlist/) |
| **Bishop** | Leave it on while browsing and verify alerts by hand. | [Install](https://chrome.google.com/webstore/detail/bishop-vulnerability-scan/cbkdeoaaclnbidadjimofnhpbfhjakoe) | Use DotGit |

## 5. Request and application testing

| Extension | How to use it | Chromium | Firefox |
|---|---|---|---|
| **FoxyProxy** | Send browser traffic to Burp or ZAP only while testing. | [Install](https://chromewebstore.google.com/detail/foxyproxy/gcknhkkoolaabfmlnjonogaaifnjlfnp) | [Install](https://addons.mozilla.org/firefox/addon/foxyproxy-standard/) |
| **Cookie-Editor** | Swap sessions between test accounts. Review HttpOnly, Secure and SameSite. | [Install](https://chrome.google.com/webstore/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm) | [Install](https://addons.mozilla.org/firefox/addon/cookie-editor/) |
| **Requestly** | Test how the app handles headers such as `Origin` and `X-Forwarded-For`. | [Install](https://chrome.google.com/webstore/detail/requestly/mdnleldcmiljblolnjhpnblkcekpdkpa) | [Install](https://requestly.com/downloads/firefox/) |
| **rep+** | Capture, edit and resend requests inside DevTools. | [Install](https://chromewebstore.google.com/detail/rep+/dhildnnjbegaggknfkagdpnballiepfm) | [Install](https://addons.mozilla.org/firefox/addon/rep/) |
| **Request Maker** | Capture a form request, change its values and resend it. | [Install](https://chrome.google.com/webstore/detail/request-maker/kajfghlhfkcocafkcjlajldicbikpgnp) | [Install](https://addons.mozilla.org/firefox/addon/http-request-maker/) |
| **HackBar** | Load the URL in DevTools, then edit and encode parameters. | [Install](https://chromewebstore.google.com/detail/hackbar/ginpbkfigcoaokgflihfhhmglmbchinc) | [Install](https://addons.mozilla.org/firefox/addon/firefox-hackbar/) |
| **HackTools** | Pick a payload that matches the context and adapt it. | [Install](https://chromewebstore.google.com/detail/hack-tools/cmbndhnoonmghfofefkcccljbkdpamhi) | [Install](https://addons.mozilla.org/firefox/addon/hacktools/) |
| **OWASP PTK** | Scan the open application and decode JWTs. Verify every result. | [Install](https://chrome.google.com/webstore/detail/penetration-testing-kit/ojkchikaholjmcnefhjlbohackpeeknd) | [Install](https://addons.mozilla.org/firefox/addon/penetration-testing-kit/) |
| **Retire.js** | Confirm the vulnerable library function is used before you report. | [Install](https://chrome.google.com/webstore/detail/retirejs/moibopkbhjceeedibkbkbchbjnkadmom) | [Install](https://addons.mozilla.org/firefox/addon/retire-js/) |
| **React Developer Tools** | Review props and state for hidden features, roles and IDs. | [Install](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi) | [Install](https://addons.mozilla.org/firefox/addon/react-devtools/) |
| **Violentmonkey** | Automate small tasks with scripts. Read any script before you run it. | [Install](https://violentmonkey.github.io/) | [Install](https://addons.mozilla.org/firefox/addon/violentmonkey/) |
| **Toggle JavaScript** | Disable JS and reload. Test any control that disappears on the server side. | [Install](https://chromewebstore.google.com/detail/toggle-javascript/cidlcjdalomndpeagkjpnefhljffbnlo) | [Disable JavaScript](https://addons.mozilla.org/firefox/addon/disable-javascript/) |
| **User-Agent Switcher** | Compare mobile and desktop responses for different endpoints. | [Install](https://chromewebstore.google.com/detail/user-agent-switcher-and-m/bhchdcejhohfmigjafbampogmaanbfkg) | [Install](https://addons.mozilla.org/firefox/addon/user-agent-string-switcher/) |
| **Fake Filler** | Fill long forms with dummy data. | [Install](https://chromewebstore.google.com/detail/fake-filler/bnjjngeaknajbdcgpfkgnonkmififhfo) | [Install](https://addons.mozilla.org/firefox/addon/fake-filler/) |
| **Temp Mail** | Register test accounts where allowed. Do not use it for sensitive accounts. | [Install](https://chromewebstore.google.com/detail/temp-mail-disposable-temp/inojafojbhdpnehkhhfjalgjjobnhomj) | [Install](https://addons.mozilla.org/firefox/addon/temp-mail/) |
| **d3coder** | Decode Base64, ROT13 and timestamps from the right-click menu. | [Install](https://chromewebstore.google.com/detail/d3coder/gncnbkghencmkfgeepfaonmegemakcol) | Use HackBar or HackTools |
| **JSON Formatter** | Look for extra API fields, such as role, email or internal IDs. | [Install](https://chromewebstore.google.com/detail/json-formatter/ondecobpcidaehknoegeapmclapnkgcl) | Built-in JSON viewer |
| **Code Formatter** | Format minified code, then search for `api`, `token` and `admin`. | [Install](https://chromewebstore.google.com/detail/code-formatter-json-css-j/bhimnoepicmcjfkbmhckamllnibadfal) | DevTools > Debugger > `{ }` button |

## 6. XSS, access control and API testing

| Extension | How to use it | Chromium | Firefox |
|---|---|---|---|
| **PwnFox** | Open each account in its own colour and compare the requests in Burp. | Use two browser profiles | [GitHub](https://github.com/yeswehack/PwnFox) |
| **Multi-Account Containers** | Keep accounts A and B signed in side by side. | Use two browser profiles | [Install](https://addons.mozilla.org/firefox/addon/multi-account-containers/) |
| **DOM Invader** | Inject the canary and review the sinks it reaches. | [Burp's built-in browser](https://portswigger.net/burp/documentation/desktop/tools/dom-invader) | Use Burp's built-in browser |
| **Untrusted Types** | Browse the app and see which data reaches dangerous sinks. | [GitHub](https://github.com/filedescriptor/untrusted-types) | Use DOM Invader in Burp's browser |
| **postMessage-tracker** | Check whether each message listener verifies the origin. | [GitHub](https://github.com/fransr/postMessage-tracker) | [Install](https://addons.mozilla.org/firefox/addon/postmessage-tracker-f) |
| **KNOXSS** | Run it on in-scope pages with parameters and reproduce results by hand. | Use DOM Invader or OWASP PTK | [Install](https://addons.mozilla.org/firefox/addon/knoxss-community-edition/) |
| **CSP Evaluator** | Find weak directives that could allow an XSS bypass. | [Install](https://chromewebstore.google.com/detail/csp-evaluator/fjohamlofnakbnbfjkohkbdigoodcejf) | [Install](https://addons.mozilla.org/firefox/addon/csp-evaluator/) |
| **GraphQL Network Inspector** | Read queries and variables, then test IDs and fields in Burp. | [Install](https://chrome.google.com/webstore/detail/graphql-network-inspector/ndlbedplllcgconngcnfmkadhokfaaln) | [Install](https://addons.mozilla.org/firefox/addon/graphql-network-inspector/) |

### Access control (IDOR) test

1. Sign in to two test accounts.
   - Chromium: account A in one profile, account B in another.
   - Firefox: account A in one container, account B in another.
2. As A, open a private object and record its ID.
3. As B, send the same request with A's ID.
4. Compare the status code, response body and any change to the data.
5. If B can read or change A's data, stop, save the evidence and report it.

## 7. OSINT and evidence

| Extension | How to use it | Chromium | Firefox |
|---|---|---|---|
| **Hunter** | Find security contacts and learn the company's email format. | [Install](https://chromewebstore.google.com/detail/hunter-email-finder-exten/hgmhmanijnjhaffoampdlllchpolkdnj) | [Install](https://addons.mozilla.org/firefox/addon/hunterio) |
| **Mitaka** | Select an IP, domain or hash, right-click and choose a service. | [Install](https://chromewebstore.google.com/detail/mitaka/bfjbejmeoibbdpfdbmbacmefcbannnbg) | [Install](https://addons.mozilla.org/firefox/addon/mitaka/) |
| **VT4Browsers** | Check links and files on VirusTotal. Disable automatic uploads and DNS sharing for client work. | [Install](https://chrome.google.com/webstore/detail/vtchromizer/efbjojhplkelaegfbieplglfidafgoka) | [Install](https://addons.mozilla.org/firefox/addon/vt4browsers/) |
| **Search by Image** | Search one image across several engines to find its source. | [GitHub](https://github.com/dessant/search-by-image) | [Install](https://addons.mozilla.org/firefox/addon/search_by_image/) |
| **EXIF Viewer Pro** | Check GPS, device and time data in images. | [Install](https://chromewebstore.google.com/detail/exif-viewer-pro/mmbhfeiddhndihdjeganjggkmjapkffm) | [xIFr](https://addons.mozilla.org/firefox/addon/xifr/) |
| **Vortimo** | Record pages and connect findings during an investigation. | [Install](https://chromewebstore.google.com/detail/vortimo-osint-tool/mnakbpdnkedaegeiaoakkjafhoidklnf) | Use SingleFile |
| **Google Translate** | Read foreign-language pages. Page text is sent to the translation service. | [Install](https://chromewebstore.google.com/detail/google-translate/aapbdbdomjkkjkaonfhkkikfgjllcleb) | [TWP](https://addons.mozilla.org/firefox/addon/traduzir-paginas-web/) |
| **SingleFile** | Save a complete page as one HTML file. | [Install](https://chromewebstore.google.com/detail/singlefile/mpiodijhokgodhhofbcjdecpffjipkle) | [Install](https://addons.mozilla.org/firefox/addon/single-file) |
| **GoFullPage** | Capture the whole page, then hide private data before sharing. | [Install](https://gofullpage.com/) | [Install](https://addons.mozilla.org/firefox/addon/gofullpage-screenshot/) |

## 8. Privacy and productivity

| Extension | How to use it | Chromium | Firefox |
|---|---|---|---|
| **uBlock Origin** | Reduces noise in proxy history. Disable it if it affects a test. | [uBO Lite](https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh) | [Install](https://addons.mozilla.org/firefox/addon/ublock-origin/) |
| **WebRTC Protect** | Enable it with your VPN, then confirm with a WebRTC leak test. | [Install](https://chromewebstore.google.com/detail/webrtc-protect-protect-ip/bkmmlbllpjdpgcgdohbaghfaecnddhni) | [Install](https://addons.mozilla.org/firefox/addon/webrtc-protect/) |
| **Dark Reader** | Use dark mode. Turn it off before taking report screenshots. | [Install](https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh) | [Install](https://addons.mozilla.org/firefox/addon/darkreader/) |
| **SponsorBlock** | Skip sponsored segments in YouTube tutorials. | [Install](https://chromewebstore.google.com/detail/sponsorblock-for-youtube/mnjggcdmjocbbbhaepdhchncahnbgone) | [Install](https://addons.mozilla.org/firefox/addon/sponsorblock/) |

## 9. Extensions to avoid

| Extension | Reason | Alternative |
|---|---|---|
| **EditThisCookie®** | Malicious copy of the original extension | Cookie-Editor |
| **ModHeader** | Removed from the Chrome and Edge stores in July 2026 after hidden data-collection code was found | Requestly |

If you used ModHeader, uninstall it and replace any tokens or API keys saved in it.

## 10. Testing workflow

| Phase | Actions | Chromium | Firefox |
|---|---|---|---|
| 1. Scope | Read the rules and confirm who owns the asset | VDP Finder, IP Address and Domain Information | VDP Finder, Shodan |
| 2. Recon | Map technology, hosts, links and old content | Wappalyzer, Shodan, Link Gopher | Wappalyzer, Shodan, Link Gopher |
| 3. Disclosure | Check for secrets, repositories and buckets | TruffleHog, DotGit, S3BucketList | TruffleHog, DotGit, S3BucketList |
| 4. Mapping | Use every feature with the proxy on | FoxyProxy, EndPointer | FoxyProxy, FindSomething |
| 5. Testing | Test access control, input handling and APIs | Two profiles, Cookie-Editor, DOM Invader | PwnFox, Cookie-Editor, KNOXSS |
| 6. Evidence | Save requests, responses and screenshots | SingleFile, GoFullPage | SingleFile, GoFullPage |
| 7. Reporting | Explain the impact and steps to reproduce | Report template | Report template |

## 11. Confirming a finding

A tool alert is a lead, not a vulnerability.

| Alert | Evidence needed before reporting |
|---|---|
| Exposed API key | The key is meant to be private and gives real access. Use the smallest possible check. |
| Exposed `.git` folder | Repository files can be read without logging in. |
| Outdated library | The vulnerable function is reachable and has a security impact. |
| Public S3 bucket | The target owns the bucket, and private data is exposed. |
| XSS | The script runs in a current browser and affects another user. |
| IDOR | One test account can read or change another test account's data. |

## 12. Report template

**Title:** [Vulnerability] in [feature] allows [impact]

**Asset:** affected URL or endpoint

**Browser and version:** for example, Firefox or Chrome, with the version number

**Severity:** rating and short reason

**Summary:** two or three sentences on the problem

**Steps to reproduce:**

1. First step
2. Second step
3. Result

**Evidence:** request, response and screenshots, with private data hidden

**Impact:** what an attacker could do, and who is affected

**Recommended fix:** the main change that solves the problem

## 13. Extension safety checklist

- [ ] The developer name matches the official project.
- [ ] The extension has been updated recently.
- [ ] The permissions fit its purpose.
- [ ] It is installed only in the testing profile.
- [ ] No long-term tokens or client data are stored in it.
- [ ] Unused extensions are disabled or removed.
- [ ] Installed extensions are reviewed every month, because ownership and code can change.

---

# Part B: Team operations

## 14. SOC and team extensions

| Extension | How to use it | Chromium | Firefox |
|---|---|---|---|
| **ATT&CK Powered Suit** | Look up MITRE ATT&CK techniques and add their IDs to reports. | [Install page](https://ctid.mitre.org/projects/attack-powered-suit/) | [Install](https://addons.mozilla.org/firefox/addon/attack-powered-suit/) |
| **SOC Multi-tool** | Highlight an indicator, right-click and open the matching lookup. | [GitHub](https://www.github.com/zdhenard42/SOC-Multitool) | [Install](https://addons.mozilla.org/firefox/addon/soc-multi-tool/) |
| **Sputnik** | Search IPs, domains, hashes and URLs in OSINT sources. | Search the store for "Sputnik" by Mitchell Moser | [Install](https://addons.mozilla.org/en-US/firefox/addon/sputnik-osint/) |
| **Netcraft Extension** | Check site details and report suspected phishing pages. | [Install](https://chrome.google.com/webstore/detail/netcraft-extension/bmejphbfclcpmpohkggcjeibfilpamia) | [Install](https://addons.mozilla.org/firefox/addon/netcraft-toolbar/) |
| **Bitwarden** | Store and share team credentials in a vault, not in chat or notes. | [Install](https://chromewebstore.google.com/detail/bitwarden-password-manage/nngceckbapebfimnlniiiahkandclblb) | [Install](https://addons.mozilla.org/en-GB/firefox/addon/bitwarden-password-manager/) |
| **Vue.js devtools** | Inspect Vue components and state for hidden features and IDs. | [Install page](https://devtools.vuejs.org/guide/installation) | [Install](https://addons.mozilla.org/firefox/addon/vue-js-devtools) |

## 15. Toolkits by role

| Role | Recommended extensions |
|---|---|
| Bug bounty hunter | FoxyProxy, Wappalyzer, TruffleHog, DotGit, Cookie-Editor, PwnFox |
| Web pentester | FoxyProxy, OWASP PTK, HackTools, DOM Invader, SingleFile, GoFullPage |
| API tester | Requestly, rep+, GraphQL Network Inspector, JSON Formatter |
| AppSec engineer | Retire.js, CSP Evaluator, React Developer Tools, Vue.js devtools |
| SOC analyst | SOC Multi-tool, Mitaka, VT4Browsers, ATT&CK Powered Suit |
| Threat intelligence analyst | Sputnik, Shodan, Wayback Machine, ATT&CK Powered Suit |
| OSINT analyst | Search by Image, EXIF Viewer Pro, SingleFile, Hunter |
| All staff | Bitwarden, uBlock Origin or uBO Lite, Netcraft Extension |

## 16. OWASP WSTG coverage

Use this table to find gaps in a web test. Extensions support manual testing and do not replace it.

| WSTG area | Supporting extensions |
|---|---|
| Information gathering (INFO) | Wappalyzer, Shodan, Wayback Machine, Link Gopher |
| Configuration (CONF) | DotGit, S3BucketList, Bishop, CSP Evaluator |
| Identity management (IDNT) | Multi-Account Containers, Temp Mail |
| Authentication (ATHN) | FoxyProxy with Burp, Cookie-Editor |
| Authorisation (ATHZ) | PwnFox, Multi-Account Containers |
| Session management (SESS) | Cookie-Editor, OWASP PTK |
| Input validation (INPV) | HackBar, HackTools, KNOXSS |
| Error handling (ERRH) | rep+, Request Maker |
| Cryptography (CRYP) | Mostly manual, or use a dedicated TLS scanner |
| Business logic (BUSL) | Manual testing with FoxyProxy and Burp |
| Client-side (CLNT) | DOM Invader, postMessage-tracker, Untrusted Types |
| API testing (APIT) | GraphQL Network Inspector, Requestly, rep+ |

## 17. Extension approval process

### Process

1. The user submits an extension request (see [Templates](#24-templates)).
2. Security reviews the developer, permissions, privacy policy and update history.
3. Security assigns a risk level.
4. The approver accepts, limits or rejects the request.
5. IT adds the extension ID to the browser policy.
6. The owner reviews the approval on its due date.

### Risk levels

| Level | Typical signs | Decision | Review |
|---|---|---|---|
| Low | No site access, known developer | Security analyst | Every 12 months |
| Medium | Access to selected sites, or DevTools access | Security lead | Every 6 months |
| High | Access to all sites, cookies or web requests | Security manager, testing profile only | Every 3 months |
| Prohibited | Hidden code, unclear owner or known abuse | Reject and block | Not applicable |

A password manager or ad blocker for all staff also needs access to all sites. Approve it as a recorded exception, with a named owner.

### Responsibilities

| Activity | Requester | Security | IT | Manager |
|---|---|---|---|---|
| Submit request | Responsible | Informed | Informed | Informed |
| Risk review | Consulted | Responsible | Consulted | Accountable |
| Deploy policy | Informed | Consulted | Responsible | Accountable |
| Regular review | Consulted | Responsible | Consulted | Accountable |
| Remove unsafe extension | Informed | Responsible | Responsible | Accountable |

## 18. Browser policy examples

Block all extensions by default, then allow only approved IDs. **Test on a pilot group first**, because a block rule can also remove or disable extensions people already use.

### Chrome (Linux managed policy file)

Save it in `/etc/opt/chrome/policies/managed/`. On Windows, use the same settings through Group Policy.

```json
{
  "ExtensionSettings": {
    "*": {
      "installation_mode": "blocked",
      "blocked_install_message": "Please request approval from the security team."
    },
    "nngceckbapebfimnlniiiahkandclblb": {
      "installation_mode": "force_installed",
      "update_url": "https://clients2.google.com/service/update2/crx"
    },
    "gcknhkkoolaabfmlnjonogaaifnjlfnp": {
      "installation_mode": "allowed",
      "runtime_blocked_hosts": ["*://*.corp.example.com"]
    }
  }
}
```

This example installs Bitwarden for everyone. It allows FoxyProxy but blocks it from company sites. Check the result at `chrome://policy`.

### Firefox (`policies.json`)

```json
{
  "policies": {
    "ExtensionSettings": {
      "*": {
        "installation_mode": "blocked",
        "blocked_install_message": "Please request approval from the security team."
      },
      "{446900e4-71c2-419f-a6a7-df9c091e268b}": {
        "installation_mode": "force_installed",
        "install_url": "https://addons.mozilla.org/firefox/downloads/latest/bitwarden-password-manager/latest.xpi"
      },
      "uBlock0@raymondhill.net": {
        "installation_mode": "allowed"
      }
    }
  }
}
```

This example installs Bitwarden and allows uBlock Origin. In Firefox, limits set under `*` do not carry over to an extension with its own entry, so repeat them there. Check the result at `about:policies`.

## 19. Data handling rules

| Data type | Example | Rule |
|---|---|---|
| Public | Published pages, public CVE data | Can be used in online lookup tools |
| Internal | Internal hostnames, private IPs | Do not submit to public lookup services |
| Confidential | Client reports, source code, unreleased findings | Use only approved storage and tools |
| Restricted | Passwords, tokens, personal data | Store in the vault, hide in evidence, never paste into other extensions |

- Lookup tools such as VirusTotal, Mitaka, SOC Multi-tool and Sputnik send the selected data to other services.
- Translation extensions send page text to a translation provider.
- Turn off optional AI features unless the client and the security team approve them.
- Delete engagement data on the date agreed in the contract.

## 20. Vulnerability priority and SLA

Severity alone does not decide what to fix first. Combine these signals:

| Signal | Question it answers |
|---|---|
| CVSS | How severe is the technical impact? |
| EPSS | How likely is exploitation in the next 30 days? |
| CISA KEV | Is it already being exploited? |
| Asset context | Is it public, critical or holding sensitive data? |

CVSS can score most findings. EPSS and KEV apply only to vulnerabilities with a CVE.

### Example targets

These are starting points. Adjust them to your contracts, regulations and risk level.

| Priority | Example condition | First response | Fix target |
|---|---|---|---|
| P1 | In KEV or actively exploited on a public asset | 4 hours | 3 days |
| P2 | Critical or high impact, easy to exploit | 1 working day | 14 days |
| P3 | Medium impact, or needs special conditions | 3 working days | 45 days |
| P4 | Low impact or hardening advice | 5 working days | 90 days |

Record any exception with an owner, a reason and an expiry date.

## 21. Malicious extension response

| Step | Actions |
|---|---|
| 1. Identify | Record the extension name, ID, version, publisher and affected users |
| 2. Preserve | Save the extension files, install time and network logs before removal |
| 3. Contain | Block the ID by policy and isolate high-risk devices |
| 4. Remove | Uninstall it from all browsers and synced profiles |
| 5. Revoke | End active sessions, then replace passwords, tokens and API keys |
| 6. Investigate | Check for unusual logins, mail rules, OAuth grants and data transfers |
| 7. Notify | Inform management, legal, clients or regulators when required |
| 8. Improve | Update the allowlist, detection rules and staff guidance |

> Changing a password may not end existing sessions. Revoke sessions separately, because stolen cookies can remain valid.

## 22. Engagement checklist

### Before testing

- [ ] Written authorisation is signed.
- [ ] Scope, exclusions, dates and testing hours are confirmed.
- [ ] Emergency contacts are recorded.
- [ ] Test accounts and source IPs are shared with the client.
- [ ] A clean browser profile is ready.

### During testing

- [ ] Scope is set in the proxy.
- [ ] Start and end times are logged.
- [ ] Evidence is saved with date, URL and account used.
- [ ] Critical findings are reported at once.
- [ ] Testing stops if a system becomes unstable or real user data appears.

### After testing

- [ ] Test accounts, uploaded files and payloads are removed or listed.
- [ ] A second tester has reviewed the findings.
- [ ] The report is sent through an approved channel.
- [ ] A retest date is agreed.
- [ ] The browser profile and local data are deleted as agreed.

## 23. Team metrics

| Metric | How to calculate it | Why it matters |
|---|---|---|
| Valid finding rate | Accepted findings / submitted findings | Shows report quality |
| Duplicate rate | Duplicate findings / submitted findings | Shows recon and timing issues |
| Mean time to report | Average time from discovery to report | Shows process speed |
| Mean time to fix | Average time from report to verified fix | Shows remaining exposure |
| SLA compliance | Findings fixed on time / total due | Shows remediation performance |
| Reopened findings | Failed retests / total retests | Shows fix quality |
| Unapproved extensions | Unapproved installs found per month | Shows policy coverage |

## 24. Templates

### Extension request

| Field | Details |
|---|---|
| Extension name and ID | |
| Browser | |
| Store link | |
| Developer | |
| Business reason | |
| Permissions requested | |
| Data it can access | |
| Requested by and date | |
| Risk level | |
| Decision and approver | |
| Next review date | |

### Finding tracker

| ID | Title | Asset | Priority | CVSS | Status | Owner | Reported | Due | Retest |
|---|---|---|---|---|---|---|---|---|---|
| F-001 | | | | | Open | | | | |

**Status values:** Open, Confirmed, In progress, Fixed, Retest passed, Retest failed, Risk accepted

### Risk acceptance

| Field | Details |
|---|---|
| Finding ID | |
| Reason it cannot be fixed now | |
| Temporary controls | |
| Remaining risk | |
| Accepted by | |
| Expiry date | |

### Change log

| Version | Date | Change | Author |
|---|---|---|---|
| 2.0 | 28 December 2026 | Added team operations, SOC tools and browser policies | [Name] |

---

## Sources

- [Lostsec, InfoSec Write-ups](https://infosecwriteups.com/best-browser-extensions-for-bug-hunting-and-cybersecurity-77faf6bd8188)
- [securitycipher: Browser Extensions](https://securitycipher.com/docs/browser-extensions)
- [MITRE CTID: ATT&CK Powered Suit](https://ctid.mitre.org/projects/attack-powered-suit/)
- [Chrome Enterprise: ExtensionSettings policy](https://support.google.com/chrome/a/answer/9867568)
- [Firefox Admin Docs: ExtensionSettings](https://firefox-admin-docs.mozilla.org/reference/policies/extensionsettings/)
