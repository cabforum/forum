# Entity Authentication Working Group Charter - Version 0.1

The mission of the **Entity Authentication Working Group** (the "EAWG") is to develop, adopt, and maintain requirements for the issuance and management of certificates that assert the `id-kp-clientAuth` (OID 1.3.6.1.5.5.7.3.2) and/or `id-kp-serverAuth` (OID: 1.3.6.1.5.5.7.3.1) Extended Key Usages for uses outside web browsers (such as TLS authentication, EAP-TLS, IKEv2, and adjacent smart card logon deployments, among others). The requirements are intended to create a common, independently auditable trust framework so that relying parties other than the Issuer or Subscriber can authenticate remote servers and clients on the basis of consistent issuance practices rather than bilateral arrangements.

**End date**: The EAWG is chartered indefinitely until it is dissolved as specified in Bylaw 5.3.2(3).

**Initial Working Group Chair(s)**: Adam Fiock (ssl.com)

**Initial Team Contact(s)**: Stephen Davidson (DigiCert), Trevoli Ponds-White (Amazon Web Services), Chad Dandar (Cisco Systems)

**Meeting Schedule**: Generally a teleconference every two weeks, and Face to Face meetings in conjunction with Forum meetings.

**Type(s) of Voting Members Eligible to Participate**: Certificate Issuers, Certificate Consumers.

**Voting Structure for WG**: Two-thirds or more of the votes cast by voting Members must be in favor of a ballot for it to be adopted. 

## 1. **Working Group Scope**

### 1.1 **Summary of Working Group Goals and Objectives**

Authentication using X.509 certificates is long established in enterprise and bilateral deployments, where the relying party configures its own trust anchors and validation rules. It is comparatively undefined where the relying party and the Subscriber are unaffiliated and no such bilateral arrangement is practical, and where the relying party therefore depends on a certificate issued by a third party CA under a shared trust anchor.

Until recently, this gap was partly obscured because certificates issued under the TLS Baseline Requirements commonly asserted both `id-kp-serverAuth` and `id-kp-clientAuth`. Root program policies are removing that entanglement in favour of single-purpose hierarchies. That direction is not revisited by this Charter. Its consequence, however, is that certificates used for non-browser entity authentication between unaffiliated parties will be issued outside any Forum guideline, with no agreed validation practices, no certificate profile, and no audit scheme addressed to their particular risks.

The purpose of the EAWG is to close that gap. The Working Group will first establish, and document, a set of client authentication use cases which require a shared trust framework. It will then develop requirements sufficient to make such certificates interoperable and their issuance auditable. A later goal may include the creation of voluntary baseline targets for private PKI that wish to pursue audit.

The Working Group will leverage existing work rather than duplicate it. Validation methods in the TLS Baseline Requirements and the S/MIME Baseline Requirements, the certificate profile conventions established by both, and the identity frameworks used by ETSI EN 319 411-1 and by sectoral schemes such as the ASC X9 PKI are all expected to inform the Working Group's deliverables. The Working Group will coordinate with the Server Certificate Working Group and the S/MIME Certificate Working Group so that requirements do not conflict or overlap.

### 1.2 **Success Criteria**

* Publication of a use case and trust model report that identifies the authentication use cases requiring a shared trust framework, and the relying party communities that might consume certificates issued under it.
* Prepare a ballot to adopt EAWG Baseline Requirements guidelines version 1.

### 1.3 **Minimum Requirements**

The EAWG will seek to:

* Comply with all applicable laws, rules and regulations.
* Comply with the CAB Forum IPR Policy and Bylaws.
* Structure its guidelines in accordance with the RFC 3647 framework.
* Conduct its work transparently, including through the publication of minutes and the use of public mailing lists.
* Give due consideration to the security, stability and resiliency of existing deployments, and avoid unintended adverse effects on use cases that are outside the scope of this Charter.

### 1.4 **Out of Scope**

The following are out of scope for the EAWG:

* Certificates that are intended for publicly available websites that assert only `id-kp-serverAuth`, which are the responsibility of the Server Certificate Working Group.
* Certificates asserting `id-kp-emailProtection`, which are the responsibility of the S/MIME Certificate Working Group. Where a use case involves both client authentication and email protection, the EAWG will coordinate with the SMCWG to determine the appropriate venue rather than issue competing requirements.
* Certificates asserting `id-kp-codeSigning` or `id-kp-timeStamping`.
* Authorization, entitlement, and access control decisions made by a relying party after successful authentication.
* The design of authentication protocols, which is the responsibility of the IETF and other standards bodies.
* Root program policy, inclusion criteria, and trust store operation, which remain matters for the operators of those programs.

## 2. **Summary of Work**

### 2.1 **Guidelines**

The Working Group will deliver the following:

* Draft of guidelines for EAWG review
* Draft of ballot for approval of guidelines
* Ballot approval of guidelines
* Maintenance of guidelines

Final Guidelines:

* *Baseline Requirements for the Issuance and Management of Entity Authentication Certificates*, addressing at a minimum:
  * the identifiers that may be asserted as the Subject of an Entity Authentication certificate, and the methods by which a CA verifies the Applicant's control of, or entitlement to, each such identifier;
  * certificate profiles for Subscriber certificates, Issuing CA certificates, and Root CA certificates, including which extensions are required, permitted, and prohibited;
  * key management, certificate lifecycle, validity periods, and revocation and status services, taking account of relying party behaviour in entity authentication;
  * CA operational practices, physical and logical security, incident response, and disclosure, subject to coordination with other Forum CWGs to ensure consistency and avoid redundancy.

### 2.2 **Other Deliverables**

The EAWG may work on related deliverables and non-normative documents, such as:

* A use case and trust model report, as described in Section 1.2.
* Recommendations to the relevant audit scheme owners, including the WebTrust Task Force and the ACAB'c, regarding audit criteria suitable for non-browser entity authentication certificates, and a proposed timetable for their availability.
* Guidance on the migration of existing deployments away from certificates asserting multiple Extended Key Usages.
* Liaison statements and non-normative commentary directed to other Forum Working Groups and to external organizations.

### 2.3 **Milestones**

The initial milestones are as follows. Such milestones may be modified or replaced by consensus of the Working Group members.

  1. Within three months of chartering: confirmation of the initial membership list, election of Chair and Vice Chair, and agreement of a work plan addressing the following milestones.
  2. Agreement of a roadmap of use cases to be added to the Guideline.
  3. Agreement of the certificate profiles.
  4. Agreement of the validation requirements for each supported identifier type.
  5. First complete Draft Guideline circulated for Working Group review.

## 3. **Membership**

### 3.1 **Membership Criteria**

The EAWG shall have two classes of voting membership, Certificate Issuers and Certificate Consumers, which shall have equal standing in the decisions of the Working Group. The Working Group shall also include Interested Parties, Associate Members, and Probationary Members, as defined in the Bylaws.

No organization may hold voting membership in more than one class at the same time. An Applicant that satisfies the criteria for both classes SHALL indicate the single class under which it applies, and may change class only by re-applying.

(a) The Working Group shall consist of two classes of voting members meeting the following criteria:

 1. Certificate Issuer: A Certificate Issuer eligible for voting membership MUST meet all of the following criteria:

   (i) It operates a Certification Authority that issues Certificates asserting `id-kp-clientAuth` and/or non-browser `id-kp-serverAuth` to Applicants with which it is not Affiliated.
   (ii) It has a publicly available audit report or attestation statement, based upon publicly available audit criteria or an attestation scheme relevant to the issuance of entity authentication certificates. This includes, but is not limited to: WebTrust for CAs v.2.0 or newer; or ETSI EN 319 411-1, which includes normative references to ETSI EN 319 401 (the latest version of the referenced ETSI documents should be applied). The audit report MUST report on the operational effectiveness of controls for a historic period of at least 60 days; no more than 27 months may have elapsed since the beginning of the reported-on period and no more than 15 months since the end of it; and the report MUST have been prepared by a natural or legal person duly authorized or licensed to conduct audits according to the relevant criteria or scheme.

 2. Certificate Consumer: The defining characteristic of a Certificate Consumer is that it decides, on behalf of relying parties other than itself, which CAs may be relied upon for entity authentication, and publishes that decision. A party that merely accepts client certificates under trust decisions made by someone else is not a Certificate Consumer. A Certificate Consumer eligible for voting membership MUST meet all of the following criteria:

   (i) It produces and maintains software, or operates a service, that authenticates remote parties by validating Certificates for non-browser entity authentication using `id-kp-clientAuth` and/or non-browser `id-kp-serverAuth`, and that software or service is generally available to the public, whether commercially or as open source. The qualifying product or service MUST have been generally available for at least twelve (12) months before the date of application.
   (ii) The qualifying product or service is relied upon by organizations that are not Affiliated with the Applicant, such that the Applicant's trust decisions affect parties other than itself and its Affiliates.
   (iii) It establishes and maintains a non-browser entity authentication Trust Program, meaning a documented set of policies by which it determines which CAs, including CAs with which it is not Affiliated, are accepted by the qualifying product or service for non-browser entity authentication.  The Certificate Consumer must undertake to require conformance in its Trust Program within 16 months of availability of corresponding audit criteria for the first Final Guideline.

(b) Applicants must supply the following information. 

An Applicant SHALL supply:

   * confirmation of the single class under which it applies;
   * the organization name as it is to appear on the Forum website and in Forum documents;
   * the URL of its main website;
   * names and email addresses of the designated representatives who will participate;
   * emergency contact information for security issues related to certificate trust;
   * disclosure of all Affiliations with any other Member or Applicant of this Working Group.

A Certificate Issuer Applicant SHALL additionally supply the URL of its current qualifying audit report.

A Certificate Consumer Applicant SHALL additionally supply:

   * the name of, and public URL for, the qualifying product or service, and evidence of the date from which it has been generally available;
   * the public URL of its non-browser entity authentication Trust Program, and evidence of the date from which it has been published;
   * the list of CAs currently accepted under that program, including at least one with which the Applicant is not Affiliated;
   * evidence of reliance by unaffiliated organizations, which may take the form of published customer or user references, package or platform distribution statistics, publicly documented deployments, or an attestation from an officer of the Applicant stating the number of unaffiliated organizations relying on the qualifying product or service.

(c) Approval process: An Applicant SHALL become a Member once the EAWG has determined by consensus among the Members during an EAWG Meeting or Teleconference that the Applicant meets all of the requirements above or, upon the request of any Member of the EAWG, by a Ballot among Members of the EAWG. Acceptance by consensus shall be determined, or a Ballot of the Members shall be held, after the Applicant indicates that it has presented all information required above, has responded to all follow-up questions from the EAWG, and has complied with the requirements of Bylaw 5.5.

Certificate Issuer applicants that are not actively issuing non-browser entity authentication certificates but otherwise meet these membership criteria MAY request that the EAWG grant them an invitation for Associate Member status in accordance with Bylaw 3.1, subject to conditions designated by the EAWG.

To confirm the list of initial Members, at least two-thirds of the organizations on the Chair's list of proposed, qualifying Members SHALL publicly vote in favor of adopting the list of Members. If the initial list fails to be adopted, the Chair SHALL consider the feedback and MAY update the initial list, and a subsequent vote using these same rules shall be performed. If an initial list of Members cannot be agreed upon, the EAWG shall be dissolved.

The EAWG shall include Interested Parties, Associate Members, and Probationary Members, as defined in the Bylaws.

### 3.2 **Ending Membership**

Members may resign from the Working Group at any time. Resignation does not prevent a Member from potentially having continuing obligations, under the Forum's IPR Policy or any other document.

(a) Certificate Consumer: A Certificate Consumer Member's membership may be suspended if any of the following become true:

   * it stops providing support for its qualifying product or service;
   * its qualifying product or service ceases to authenticate remote parties using Certificates asserting `id-kp-clientAuth` and/or non-browser `id-kp-serverAuth`; and
   * it ceases to maintain or publish a conforming non-browser entity authentication Trust Program, or that program ceases to accept any CA with which the Member is not Affiliated.

(b) Certificate Issuer: A Certificate Issuer's membership may be suspended if any of the following become true:

   * it fails to perform and disclose its membership-qualifying audit and fifteen (15) months have elapsed since the end of the audit period of its last successful qualifying audit;
   * its qualifying audit is revoked, rescinded or withdrawn;
   * it ceases to issue Certificates asserting `id-kp-clientAuth` and/or non-browser `id-kp-serverAuth`.

Any Voting Member who believes any of the above circumstances is true of any other Voting Member, that Voting Member may report it on the Working Group Public Mail List. The Working Group Chair will then investigate, including asking the reported Voting Member for an explanation or appropriate documentation. If evidence of continued qualification for membership is not forthcoming from the reported Voting Member within five (5) working days, the Working Group Chair will announce that such Voting Member is suspended and has become a Probationary Member, such announcement to include the clause(s) from the above list under which the suspension has been made.

A Probationary Member who believes it has now re-met the membership criteria under the relevant clauses shall post evidence to the Working Group Public Mail List. The Working Group Chair will examine the evidence, and if appropriate, reinstate the member to voting status, by public announcement.

Where the Chair's determination is disputed by the affected Member or by any other Member, the question SHALL be decided by ballot of the EAWG under Section 7.

A Probationary Member may participate in this Working Group and Forum Meetings, Teleconferences, and on this Working Group and the Forum's discussion lists as set forth in the Bylaws.

Votes cast before a Voting Member's suspension is announced will stand.

### 3.3 **Application Process**
Applicants shall supply the information set out in Section 3.1(b) and follow the process set out in Section 3.1(c).

Existing CA/Browser Forum Members seeking to participate in the EAWG, in accordance with Bylaw 5.3.1(3), MUST formally declare their intent to participate in writing and provide the EAWG Chair with this declaration and evidence that they meet the criteria set forth above. Such Applicants SHALL become Members of the EAWG as determined by consensus during an EAWG Meeting or Teleconference, or upon the request of any Member of the EAWG, by a Ballot among Members of the EAWG.

## 4. **Dependencies and Liaisons**

### 4.1 **CAB Forum Groups**

The EAWG will coordinate with, and seek guidance from, the following other CAB Forum Working Groups:

* Server Certificate Working Group, regarding the separation of Extended Key Usages, the transition of existing deployments, and the reuse of validation methods and certificate profile conventions.
* S/MIME Certificate Working Group, regarding certificates that serve both client authentication and email protection purposes, and regarding the validation of natural person and legal entity identity.
* Network Security Working Group, regarding CA operational and network security requirements. The NetSec WG charter may require a coordinated amendment if the NCSSRs are to cover EAWG guidelines.
* Forum Infrastructure Subcommittee, regarding mailing lists, wiki, and publication of documents.

### 4.2 **External Groups**

The EAWG may coordinate with, and seek guidance from, the following outside organizations:

* IETF, in particular working groups concerned with TLS, PKIX successors, and certificate management protocols.
* The WebTrust Task Force and the Accredited Conformity Assessment Bodies' Council (ACAB'c), regarding audit criteria applicable to non-browser entity authentication certificates.
* ETSI Technical Committee on Electronic Signatures and Trust Infrastructures (TC ESI).
* Accredited Standards Committee X9, regarding financial sector client authentication.
* Such other organizations, including operators of sectoral and device identity trust frameworks, as the Working Group determines to be relevant.

## 5. **Participation**

To be successful, the EAWG is expected to have 10 or more active participants for its duration. The Working Group participants are expected to contribute an appropriate number of hours per week towards the Working Group’s activities.

## 6. **Communication**

Most Working Group teleconferences will focus on discussion of particular specifications, and will be conducted on an as-needed basis. This group will conduct its work primarily on the EAWG mailing list, which is available to the public. Information about the group will be available via the CAB Forum website.

## 7. **Decision Process**

The EAWG  will seek to make decisions when there is consensus and with due process. The expectation is that, typically, the Working Group Chair or other participant makes an initial proposal, which is then refined in discussion with the Working Group participants, and consensus emerges with little formal voting being required. However, if a decision is necessary for timely progress, but consensus is not achieved after careful consideration of the range of views presented, the Working Group Chair should put the question out for voting within the WG (using email and/or web-based survey techniques) and record a decision, along with any objections. The matter should then be considered resolved unless and until new information becomes available.

Quorum is the average number of Member organizations (cumulative, regardless of class) that have participated in the previous three (3) EAWG Meetings or Teleconferences, not counting subcommittee meetings thereof. No Ballots shall be adopted until at least three (3) meetings have occurred and quorum has been determined.

A Member admitted after a ballot has been proposed may not vote on that ballot.

The EAWG may establish subcommittees, by formal ballot, to address any of the EAWG's business as specified in the ballot. Subcommittees are open to all EAWG Members and must post all agendas and minutes on a public mail list.

## 8. **IPR Policy**

The EAWG is subject to the current version of the CAB Forum Intellectual Rights Policy (the “IPR Policy”).

To promote the widest adoption of the CAB Forum Guidelines, CAB Forum seeks to issue Final Guidelines and Final Maintenance Guidelines that can be implemented, according to the IPR Policy, on a CAB Forum Royalty-Free License basis. For information about exclusion of Essential Claims, see Section 4 of the IPR Policy.

## 9. **About this Charter**

This EAWG Charter has been created according to Section 5.3.1 of the Bylaws of the CAB Forum. In the event of a conflict between this charter and any provision in either the Bylaws or the IPR Policy, the provision in the Bylaws or IPR Policy shall take precedence.
