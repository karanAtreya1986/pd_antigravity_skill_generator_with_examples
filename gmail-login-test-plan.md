# Test Plan: Gmail Login Page

## 1. Test Plan Identifier
`TP-GMAIL-LOGIN-001-20260128`

## 2. Introduction
This test plan provides a comprehensive strategy for testing the authentication flow of Gmail (Google Accounts). Given Google's multi-step authentication and high security standards, this plan focuses on functional correctness, security (2FA/MFA), and user experience across major platforms.

## 3. Test Items (Scope)
- **Target URL:** https://accounts.google.com/
- **Components:**
    - Identifer Field (Email/Phone)
    - Password Input (on subsequent screen)
    - 2-Step Verification (Prompts, SMS, TOTP, Security Keys)
    - "Forgot Email" and "Forgot Password" workflows
    - Account Switcher / "Use another account"
    - "Stay signed in" session management

## 4. Features to be Tested
- [ ] **Multi-step Identifier-First Flow**: Verification that the password field only appears after a valid email/phone is entered.
- [ ] **Standard Authentication**: Successful login with valid credentials.
- [ ] **2-Step Verification (2FA)**:
    - Google Push Prompts (Mobile)
    - Authenticator App (TOTP)
    - SMS/Call verification
    - Hardware Security Keys (FIDO2/WebAuthn)
    - Backup Codes
- [ ] **Account Recovery**: 
    - Password reset via recovery email.
    - Identity verification via phone.
- [ ] **SSO / SAML Integration**: Redirection for enterprise (Google Workspace) users to external IdPs.
- [ ] **Negative Testing**:
    - Invalid email formats.
    - Incorrect passwords.
    - Expired 2FA codes.
    - Brute force protection/Account lockout.
- [ ] **Session Security**: "Secure", "HttpOnly", and "SameSite" cookie attributes check.

## 5. Features NOT to be Tested
- [ ] Internal Gmail features (Inbox, Compose, Search) post-authentication.
- [ ] Google Workspace Admin Console settings (outside of their effect on login).

## 6. Test Strategy (Approach)
- **Methodology:** Systematic Black Box and Security-focused Testing.
- **Tools:** Playwright (Web automation), Manual Mobile Testing (for Push Prompts).
- **Types of Testing:** Functional, Security (MFA), UI/UX (Accessibility), Cross-browser (Chrome, Safari, Firefox, Edge).

## 7. Item Pass/Fail Criteria
- **Pass:** All login methods (Standard, 2FA, SSO) function as intended; security boundaries are maintained; error messages are helpful but not revealing.
- **Fail:** Authentication bypass; failure to prompt for 2FA when enabled; sensitive credentials exposed in URL/logs.

## 8. Test Deliverables
- [ ] Test Case Repository (e.g., in TestRail or Markdown)
- [ ] Automated Regression Suite (Playwright)
- [ ] MFA Compatibility Matrix
- [ ] Security Audit Report (Cookie and Session headers)

## 9. Testing Tasks
1. Map out all possible 2FA paths.
2. Verify "Identifier-First" logic handles non-existent users gracefully (without leaking account existence if possible).
3. Test session persistence across browser restarts.
4. Validate responsive design on small-screen mobile devices.

## 10. Environmental Needs
- Test Accounts: Standard Gmail, Google Workspace (SSO enabled), Accounts with various 2FA types.
- Devices: Physical Android/iOS devices for Google Push Prompts.
- Browsers: Latest stable versions of all major browsers.

## 11. Schedule
| Milestone | Start Date | End Date |
|-----------|------------|----------|
| Requirement Analysis | 2026-01-28 | 2026-01-28 |
| Scenario Scripting | 2026-01-29 | 2026-01-30 |
| Execution (MFA focus) | 2026-01-31 | 2026-02-01 |
| Final QA Sign-off | 2026-02-02 | 2026-02-02 |

## 12. Risks and Contingencies
- **Risk:** Automated SMS/OTP interception is difficult. **Mitigation:** Use mockable OTP providers or internal Google test environments if available; otherwise, manual verification.
- **Risk:** New UI changes by Google during testing. **Mitigation:** Use robust CSS/XPath selectors that target ARIA labels and data attributes.

## 13. Approvals
| Name | Role | Signature |
|------|------|-----------|
| | Security Lead | |
| | QA Manager | |
