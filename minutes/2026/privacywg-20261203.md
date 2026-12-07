# Privacy Working Group, 3 December 2026

## Attendees

1. Nick Doty (CDT)

2. Pete Snyder (Brave)

3.  Tara Whalen (W3C)

4. Ted Hardie (Invited Expert)

5. Will Bamberg (Open Web Docs)

6.  Bhavani Shankar Garikapati (Invited Expert)

7. Don Marti (Invited Expert)

8. Justin Brookman (Consumer Reports, Invited Expert)

9.  Nishitha Dey (Microsoft)

10. Iris Zhou (Microsoft)

11. Ehsan Toreini (Samsung)

12. Aram Zucker-Scharff (The Washington Post)

Apologies: 

    Joey Stanford

Chair: Nick Doty

Scribe(s): Bhavani Shankar Garikapati

## Agenda

### 1. Introductions, Code of Conduct

Welcome Nishitha, Iris, and Will. 

### 2. Open Web Docs / reviewing documentation on web tracking

- links and materials: https://github.com/w3c/privacywg/issues/28#issuecomment-6959417821

Will: We have the privacy primer that covers various privacy principles, based on the W3C Privacy Principles statement. a guide on privacy threat modeling. a short description of some privacy regulations, GDPR and CCPA. Different browsers have different implementations when it's comes to anti-tracking. What I am interested in, is 1) Overall feedback: what do you want web developers should know about web privacy 2) Provide feedback on any significant gaps in the document. Please reach out to me, file issues in github or add comments to the google doc. I am looking for people who can provide input about browser engine specific details. 

Pete:  This would be terrific resource for everyone. I work at brave, I am happy to talk to provide details, provide some papers I have written on this topic. 

Nick: We can definitely help with introductions to the experts.  We have spent lot of time in this group talking about third party cookies etc.  This should be a prominent distinction to communicate to web developers, even though many will already know it.

Will: On third party cookies, some call them as cross-site cookies. Should we adopt a terminology on this ? 

Aram: Cross-site cookies is more technical accurate term. Third-party cookie is well known in the lexicon. Either should work fine. 

### 3. GPC:

#### TAG review responses

Justin:  [Address small TAG issues for wide review · Issue #164 · w3c/gpc · GitHub](https://github.com/w3c/gpc/issues/164#issue-6229927652) , [Fix small TAG issues for wide review (issue #164) by SebastianZimmeck · Pull Request #171 · w3c/gpc · GitHub](https://github.com/w3c/gpc/pull/171), [Update state legal guidance on GPC by j-br0 · Pull Request #166 · w3c/gpc · GitHub](https://github.com/w3c/gpc/pull/166)

Please look at the pull request, 171 to address TAG feedback, and 166 to update the Legal and Implementation Guide.  Some states are mandating the GPC, so we are updating state legal guidance on GPC. 

#### Service Workers

Pete:  Technical concerns: 

1) Service worker definition is not binding to a single site. 

2) Implementation concerns: 1) difficult to guarantee synchronization of the value changes in different processes where there is a shared worker.

Suggestion: service workers wouldn't have direct access to the value, but should instead contact the top-level page.

Aram: Site that initiates the service worker, it should communicate the GPC state to the service worker. 

Pete: guidance is that service worker should always dynamically check with the top-level page.

Ted: +1 to include in the spec, given the feedback.

Pete: it will be on me to implement the change

Aram: can offer the non-normative text.

Reviewers for the other PRs, at least including Pete

### 4. Reviews: (either presented reviews, or updates)

#### Agentic Web charter

- review request: [[wg/agenticweb] Agentic Web Group Charter · Issue #244 · w3cping/privacy-request · GitHub](https://github.com/w3cping/privacy-request/issues/244)

- reviewer: Pete, Nick

Nick: had previously discussed around WebMCP, and the potential large privacy and security risks, and agreed that we should have a dedicated deliverable on that privacy and security guidance as it would be fundamental. This charter includes such a deliverable.

Pete: Some of the deliverables they are describing, some of the definitions are loose. The charter is not the place to review the substance of the spec. But, I gave high level guidance.  

Ted: Some of the IETF proposals related to agentic AI are privacy nightmare. 

Examples of IETF work: webbotauth, wimse, aipref, urn review group discussed in saag

#### WebRTC RTCRtpReceiver decoder events and receiver-specific hardware exposure

- review request: [RTCRtpReceiver decoder events and receiver-specific hardware exposure 2026-10-01 &gt; 2026-10-14 · Issue #238 · w3cping/privacy-request · GitHub](https://github.com/w3cping/privacy-request/issues/238)

- lead reviewer: Pete

Pete: New behavior exposes the underlying hardware. I have four broad comments: 1) Group did a good job of locking down to a specific session. 2) Text has some nitty gitty errors, cross reference to other specs that makes it little ambigious. 3) Fair amount of existing behavior (eg: packet loss) that we should revisit from privacy perspective. 4) Stasitical information may not be beneficial to the users, but could also be part of a general control for users to choose whether they want to participate in analytics/review, as we have discussed with WebPerf group.

Nishitha: What are next steps?

Pete: End result of review is to document them in your repo as issues. These issues are expected to be addressed. But this privacy review can be closed on the issues are opened.

#### CSS Color 4 & 5

- requests
  
  - [css-color-5 2026-10-20 &gt; 2026-12-20 · Issue #241 · w3cping/privacy-request · GitHub](https://github.com/w3cping/privacy-request/issues/241)
  
  - [CSS Color 4 2026-10-09 &gt; 2026-12-09 · Issue #239 · w3cping/privacy-request · GitHub](https://github.com/w3cping/privacy-request/issues/239)

- lead reviewer: Pete

Pete: two distinct reviews, but not concerned about the privacy implications here.

#### WebAuthn

- review request: [WebAuthn Cross-Device Fallback URL Extension Review · Issue #243 · w3cping/privacy-request · GitHub](https://github.com/w3cping/privacy-request/issues/243)

- lead reviewer: Pete

Pete: New behavior is to show the user a new URL, if the user doesn't already have a passkey set up. URL has to be same-site, but could choose other related sites. Likely to confuse users when they don't know that sites have some common ownership/login system.

Shankar: security issues, like a subdomain takeover problem? 

Pete: that would be a risk, but not sure it's a new risk, if the attacker can register a domain within the site boundary.

Pete: Will open issue with the group. 

#### Web Application Manifest

- review request: [Web Application Manifest 2026-07-06 &gt; 2026-08-03 · Issue #217 · w3cping/privacy-request · GitHub](https://github.com/w3cping/privacy-request/issues/217)

- lead reviewer: Nick

Nick: This is most useful for installable web applications. It shows user preferences like web ui, icon etc. I reviewed it a decade ago. I had a particular concern about web-tracking. The start URL of the webapp can be very specific to the user. So, the user can be reidentified due to the uniqueness of the URL. In the Privacy Considerations, they are recommending that websites not use unique identifiers in URL.

We should try to propose some mitigations, if websites put some identifiers in URL, eg: browsers can put some checks to ensure two different users using the similar manifest file should have same URL. 

Pete: We have used a different approach in Brave. Addendum from Pete: the suggestion is to require the site to be able to reflect the must-be-common value back to the user, somewhere that is common across users.  So, at one extreme, a DNS record saying: "valid manifest landing pages: [ulrs…]", or more practical, a <eTLD+1>/.well-known/manifest-landing-pages.json, and requiring the URL be included in some value there, when fetched un-credentialed.  This is a general approach for this kind of "force a value to be common" scenarios

#### SHACL

- lead reviewer: Ted

Ted: Review is complete, ready to close. Ted asked Nick and Christine to check; Nick will double-check.

### 5. AOB

With this batch of reviews, we are clearing a lot of our backlog. Could have a call in twoweeks if there are agenda items. If not, happy new year!
