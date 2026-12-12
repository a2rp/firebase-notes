# Chapter 026: Phone Number Authentication and SMS

Phone authentication verifies that a user can receive a code at a phone number. It can be convenient, but it depends on SMS delivery, user consent, app verification, region configuration, and cost controls. A phone number is personal information, so collect and use it carefully.

## Learning goals

After this chapter, you can:

- Explain the basic SMS verification flow.
- Configure phone sign-in and region controls.
- Use a web verification challenge before requesting an SMS.
- Understand Android verification callbacks at a high level.
- Handle codes, retries, privacy, abuse, and billing responsibly.

## How the flow works

1. The user enters a phone number in international format.
2. The app proves that the request comes from an allowed app or domain.
3. Firebase requests a verification SMS.
4. The user enters the received code, or a supported platform completes verification automatically.
5. The app exchanges the verification result for a Firebase sign-in credential.
6. Authentication state updates and backend rules decide what data the user may access.

SMS delivery can be delayed or unavailable. Do not assume every user has a phone, receives texts reliably, or can use SMS privately.

## Configure the project

Enable Phone Number sign-in in the development Firebase project's Authentication settings. Configure an SMS region policy that permits only the regions your app intends to serve. Review current plan, billing, quotas, and abuse-prevention requirements before enabling real SMS sending; phone verification may require a linked billing account and can incur region-dependent charges.

Firebase processes phone numbers for sign-in and abuse prevention. Explain the collection and use to users, collect only what is needed, and follow the applicable privacy requirements for the application.

## Web setup with reCAPTCHA

Web phone authentication uses an application verifier such as Firebase's reCAPTCHA integration. Example modular setup:

    import {
      RecaptchaVerifier,
      getAuth,
      signInWithPhoneNumber
    } from "firebase/auth";

    const auth = getAuth();
    const verifier = new RecaptchaVerifier(auth, "recaptcha-container", {
      size: "normal"
    });

    async function requestSms(phoneNumber) {
      // Example only: use an actual number in E.164 format.
      return await signInWithPhoneNumber(auth, phoneNumber, verifier);
    }

Use a phone number in international E.164 format, such as +15551234567. The example is not a usable contact number. Authorized-domain and SMS-region settings must be correct. The verifier helps reduce abuse; it is not a substitute for quotas, monitoring, and safe application design.

After requesting an SMS, the web SDK returns a confirmation result. Ask the user for the code and complete the flow:

    const confirmation = await requestSms(phoneNumber);
    const credential = await confirmation.confirm(verificationCode);
    const user = credential.user;

Do not log the verification code. Disable duplicate submit actions while a request is pending and provide a clear way to request another code subject to the product's limits.

## Android flow at a high level

Android phone authentication requests verification and reports results through callbacks. Depending on device and configuration, Firebase may automatically verify the number or detect the incoming SMS. Otherwise, the app receives a verification ID, displays a code-entry form, creates a phone credential from that ID and code, and signs in with it.

The app must handle:

- Verification completed automatically.
- Code sent and awaiting user entry.
- Invalid phone number or verification code.
- App verification or device dependency failure.
- Timeout, retry, and rate-limit cases.

Test supported devices and emulators using the product's documented test-phone mechanism. Never send real SMS messages during routine automated tests.

## SMS safety and user experience

- Tell users that an SMS may be sent and that carrier charges may apply.
- Do not send repeated messages automatically without a deliberate retry policy.
- Use region restrictions, app verification, quotas, and monitoring.
- Avoid revealing whether a phone number already has an account.
- Provide an alternate sign-in method when possible.
- Do not use SMS alone for high-risk actions without evaluating stronger verification.
- Keep verification codes out of analytics, crash reports, and application logs.

## Example: safe retry behavior

If the user does not receive a code:

1. Confirm the country code and number format.
2. Let the user wait briefly and request a resend only when allowed.
3. Show a generic message for rate limits or delivery problems.
4. Offer another sign-in method when available.
5. Monitor unusual send-to-verify ratios and unexpected regional traffic.

## Exercise 1: find the missing control

The app accepts any number of phone-number submissions from an unauthenticated page and allows all SMS regions. What controls should you add?

### Answer

Use app verification such as reCAPTCHA for web, restrict allowed SMS regions, follow Firebase quotas and rate limits, prevent duplicate requests, monitor abuse, and consider billing impact. The UI should also explain that SMS may be sent.

## Exercise 2: decide what not to log

Which of these should not appear in logs: country code, verification code, Firebase UID, provider error code?

### Answer

Never log the verification code. Phone number and UID can also be personal or linkable information and should be logged only when necessary with suitable controls. A non-sensitive error code is generally safer for diagnostics, but review logs for context and data minimization.

## Coding challenge: complete code sign-in

Using the web example, write a function that accepts a confirmation result and a user-entered code, confirms the sign-in, and reports success without printing the code.

### Solution

    async function completePhoneSignIn(confirmation, codeInput) {
      const code = codeInput.trim();
      if (!code) {
        showMessage("Enter the verification code.");
        return;
      }

      try {
        const result = await confirmation.confirm(code);
        showMessage("Phone sign-in completed.");
        return result.user.uid;
      } catch (error) {
        console.error("Phone verification failed:", error.code);
        showMessage("We could not verify that code. Check it or request another.");
      }
    }

This simple example does not implement resend timers or rate limits; use current product guidance for those behaviors and never log the code.

## Quick review

- Phone auth verifies access to a number; it is not a guarantee of a person's legal identity.
- Configure region policy, app verification, and billing awareness before sending real SMS.
- Expect delayed delivery, retries, and platform-specific automatic verification.
- Protect codes and phone numbers from unnecessary logging.
- Test with fictional numbers or the supported test-phone configuration.

## Check your understanding

1. Does a verified phone number prove a user's legal identity? **No.** It proves access to a number at that moment.
2. Should an automated test send real SMS messages? **No.** Use documented fictional test numbers.
3. What should the app do before requesting SMS? **Verify the app/domain, check region and quota configuration, and inform the user that a message may be sent.**

## References

- [Phone number authentication](https://firebase.google.com/docs/auth/web/phone-auth)
