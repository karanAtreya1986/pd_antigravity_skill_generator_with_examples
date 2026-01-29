# Test Plan: VWO Login Page

## 1. Test Plan Identifier
`TP-VWO-LOGIN-001-20260128`

## 2. Introduction
This test plan covers the functional and non-functional testing of the VWO (vwo.com) login page. The objective is to ensure that users can securely and efficiently access their accounts via various authentication methods.

## 3. Test Items (Scope)
- **Target URL:** https://vwo.com/login (and potential custom domains)
- **Components:**
    - Email/Password Form
    - SSO Redirection
    - Google OAuth Integration
    - Passkey Authentication
    - Password Recovery Workflow
    - "Start Free Trial" link redirection

## 4. Features to be Tested
- [ ] **Standard Login**: Valid/Invalid email and password combinations.
- [ ] **SSO Authentication**: Redirection to Identity Provider (IdP) and back.
- [ ] **Google Login**: OAuth flow and session management.
- [ ] **Passkey Login**: Biometric/Hardware key authentication flow.
- [ ] **Password Reset**: "Forgot Password" link, email delivery (mocked/monitored), and token expiry.
- [ ] **Error Handling**: Appropriate messages for locked accounts, wrong credentials, and network failures.
- [ ] **Session Persistence**: "Keep me signed in" functionality (if applicable).
- [ ] **Responsiveness**: Mobile and tablet view alignments.

## 5. Features NOT to be Tested
- [ ] Internal Dashboard features post-login (outside of redirection success).
- [ ] Physical security of VWO servers.

## 6. Test Strategy (Approach)
- **Methodology:** Component-based Black Box Testing.
- **Tools:** Playwright (for automation), Manual Exploratory Testing.
- **Types of Testing:** Functional, UI/UX, Security (Broken Auth), Cross-browser compatibility.

## 7. Item Pass/Fail Criteria
- **Pass:** Users can log in via all supported methods; error messages are accurate; sensitive data is masked.
- **Fail:** Authentication bypass found; passwords transmitted in plain text; redirection loops; broken links to "Free Trial".

## 8. Test Deliverables
- [ ] Automated Test Suite (Playwright Scripts)
- [ ] Manual Test Case Matrix
- [ ] Execution Report (HTML)
- [ ] Security Vulnerability Summary (if any)

## 9. Testing Tasks
1. Verify field validation (HTML5 and Server-side).
2. Test session cookie attributes (Secure, HttpOnly, SameSite).
3. Validate "Forgot Password" token security.
4. Check cross-browser rendering (Chrome, Firefox, Safari).

## 10. Environmental Needs
- Access to VWO Staging environment (or live production for non-destructive tests).
- Test accounts for: Standard user, SSO user, Google-linked user.
- Browsers: Latest versions of Chrome, Edge, Safari, Firefox.

## 11. Schedule
| Milestone | Start Date | End Date |
|-----------|------------|----------|
| Preparation | 2026-01-28 | 2026-01-28 |
| Automation Scripting | 2026-01-29 | 2026-01-30 |
| Final Execution | 2026-01-31 | 2026-01-31 |

## 12. Risks and Contingencies
- **Risk:** SSO provider downtime prevents testing. **Mitigation:** Use local standard accounts as fallback.
- **Risk:** Account lockout after repeated failed attempts. **Mitigation:** Request whitelist for test IPs.

## 13. Approvals
| Name | Role | Signature |
|------|------|-----------|
| | QA Lead | |
| | Product Owner | |
