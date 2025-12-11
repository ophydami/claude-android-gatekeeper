# Google Play Store Rejection Categories

Complete reference for all major Google Play Developer Policy violations that cause rejections.

## Spam and Minimum Functionality

### Spam Policy

**Violations:**
- Publishing multiple apps with same functionality
- Creating apps that copy other apps
- Apps with no clear purpose
- Repetitive content apps
- Keyword stuffing in metadata

**Examples:**
- Multiple "flashlight" apps from same developer
- Clone apps with minor UI changes
- Apps that just show ads

### Minimum Functionality

**Requirements:**
- App must provide value beyond a website
- Must have stable, working features
- Cannot be a simple WebView wrapper
- Must justify existence as standalone app

**Rejection reasons:**
- App is just a WebView to website
- App has single trivial feature
- App crashes frequently
- Features don't work as described

**How to pass:**
- Add native functionality (notifications, widgets)
- Offline capabilities
- Device integration
- Unique app experience

## User Data Policy

### Privacy Policy Requirements

**Must have:**
- Accessible privacy policy (in-app and Play Console)
- Comprehensive data disclosure
- Clear explanation of data usage
- Information about data sharing
- Contact information

**Policy must explain:**
- What personal data is collected
- How data is used
- Who data is shared with
- Data retention period
- User rights (access, deletion)

### Data Safety Section

**Required declarations:**

1. **Data Collection:**
   - Location (precise/coarse)
   - Personal info (name, email, phone, address, IDs)
   - Financial info (purchase history, payment info)
   - Health info
   - Messages (emails, SMS, other messages)
   - Photos and videos
   - Audio files
   - Files and docs
   - Calendar
   - Contacts
   - App activity (app interactions, search history, installed apps)
   - Web browsing
   - Device info (device ID, advertising ID)

2. **Data Sharing:**
   - Which data is shared with third parties
   - Purpose of sharing

3. **Security Practices:**
   - Data encryption in transit
   - Data deletion option
   - Data handling practices

### Personal and Sensitive User Data

**Requirements:**
- Only collect data needed for app functionality
- Prominent disclosure before collection
- User consent for sensitive data
- Secure data transmission
- Handle data deletion requests

**Sensitive data types:**
- Location
- Contacts
- Camera/microphone
- Financial information
- Health data
- Authentication data
- Device identifiers

## Permissions Policy

### Permission Use Requirements

**General rules:**
- Request only permissions you need
- Request at runtime, not install time (for dangerous permissions)
- Explain why permission is needed
- Handle denial gracefully
- Don't block app if permission denied (unless truly necessary)

### Dangerous Permissions

Must be requested at runtime with explanation:

| Permission Group | Permissions |
|------------------|-------------|
| Calendar | READ_CALENDAR, WRITE_CALENDAR |
| Camera | CAMERA |
| Contacts | READ_CONTACTS, WRITE_CONTACTS, GET_ACCOUNTS |
| Location | ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION, ACCESS_BACKGROUND_LOCATION |
| Microphone | RECORD_AUDIO |
| Phone | READ_PHONE_STATE, CALL_PHONE, READ_CALL_LOG, WRITE_CALL_LOG, etc. |
| Sensors | BODY_SENSORS |
| SMS | SEND_SMS, RECEIVE_SMS, READ_SMS, RECEIVE_MMS, etc. |
| Storage | READ_EXTERNAL_STORAGE, WRITE_EXTERNAL_STORAGE |

### Restricted Permissions (Declaration Required)

**SMS and Call Log Permissions:**
- Only for default SMS/phone apps
- Must submit declaration form
- Alternative APIs must not work for use case

**QUERY_ALL_PACKAGES:**
- Must explain why you need to see all apps
- Limited approved use cases
- Submit declaration form

**ACCESS_BACKGROUND_LOCATION:**
- Must have user-facing feature requiring background location
- Submit declaration form
- May require video demonstration

**MANAGE_EXTERNAL_STORAGE:**
- For file manager apps only
- Most apps should use scoped storage
- Submit declaration form

**REQUEST_INSTALL_PACKAGES:**
- For app stores or specific use cases
- Submit declaration form

### Permission Declaration Forms

When using restricted permissions:
1. Go to Play Console > Policy and programs > App content
2. Select permission type
3. Fill out declaration form
4. Provide justification and use case
5. May need to provide video

## Device and Network Abuse

### Prohibited Behaviors

- Running background processes that drain battery
- Mining cryptocurrency
- Sending spam messages/notifications
- Unauthorized access to device resources
- Interfering with other apps
- Proxy/VPN for malicious purposes

### Background Execution Limits

**Respect Android restrictions:**
- Use WorkManager for background tasks
- Don't abuse foreground services
- Minimize wake locks
- Respect Doze and App Standby

## Deceptive Behavior

### Misleading Claims

**Violations:**
- False feature claims
- Fake testimonials
- Misleading screenshots
- Exaggerated functionality
- Impersonating other apps/brands

### Deceptive App Behavior

**Violations:**
- Hidden functionality
- Apps that install other apps without consent
- Apps that change settings without disclosure
- Phishing attempts
- Clickjacking

### Ad Deception

**Violations:**
- Fake close buttons on ads
- Ads disguised as content
- Ads that trick users into clicking
- Full-screen ads without close option
- Ads that interfere with app usage

## Malware and Unwanted Software

### Malware

**Automatic rejection for:**
- Trojans
- Spyware
- Ransomware
- Rooting tools
- Viruses

### Unwanted Software

**Violations:**
- Installing without consent
- Difficult to remove
- Collecting data without disclosure
- Bundling undisclosed software
- Deceptive installation

## Monetization and Ads

### Ad Policy

**Requirements:**
- Ads must be appropriate for content rating
- Disclose if app contains ads
- No deceptive ad placement
- Interstitials must be dismissible
- No reward ads for essential functionality

### In-App Purchases

**Requirements:**
- Clear pricing before purchase
- Working refund process
- Accurate item descriptions
- No misleading purchase flows

### Subscription Requirements

- Clear subscription terms
- Easy cancellation
- No misleading free trial terms
- Proper disclosure of auto-renewal

## Families Policy

### Designed for Families Requirements

If targeting children (under 13):

**Must comply with:**
- COPPA (Children's Online Privacy Protection Act)
- No behavioral advertising
- Limited ad SDKs (Google-certified only)
- No third-party login (with exceptions)
- Parental gate for external links
- Age-appropriate content only

**Prohibited:**
- Tracking children
- Personal data collection without consent
- Inappropriate content
- In-app purchases without parental gate
- External links without gate

### Teacher Approved Program

Additional requirements for educational apps targeting children.

## Content Rating

### IARC Rating

**Must complete:**
- Accurate questionnaire responses
- Update when content changes
- Match rating to actual content

**Rating categories:**
- PEGI (Europe)
- ESRB (Americas)
- USK (Germany)
- GRAC (South Korea)
- CLASSIND (Brazil)

### Content Rating Violations

- Rating doesn't match content
- Not updating after content changes
- Intentionally misrepresenting content

## Store Listing and Promotion

### Metadata Policy

**Title:**
- 30 characters max
- No misleading claims
- No excessive capitalization
- No emoji (unless brand name)

**Short description:**
- 80 characters max
- Accurate summary

**Full description:**
- 4000 characters max
- No keyword stuffing
- No misleading claims
- No promotional pricing

**Screenshots:**
- Must show actual app
- No misleading mockups
- Correct device frames

### Promotion Violations

- Fake reviews
- Review manipulation
- Rating manipulation
- Download fraud
- Paid promotions without disclosure

## Intellectual Property

### Trademark Violations

- Using trademarked names/logos without permission
- Confusingly similar branding
- Impersonation

### Copyright Violations

- Unauthorized content use
- Pirated media
- Copyrighted code without license

## Regional and Legal

### Regional Restrictions

- Gambling laws vary by region
- Alcohol/tobacco restrictions
- Financial services regulations
- Healthcare regulations

### Legal Compliance

- GDPR (EU)
- CCPA (California)
- LGPD (Brazil)
- Local data laws

## Rejection Appeal Process

### If Rejected

1. Review rejection reason carefully
2. Check specific policy cited
3. Make necessary changes
4. Submit appeal with explanation
5. Provide evidence of compliance

### Appeal Tips

- Be specific about changes made
- Reference exact policy
- Provide screenshots/evidence
- Be professional
- Don't argue, explain compliance
