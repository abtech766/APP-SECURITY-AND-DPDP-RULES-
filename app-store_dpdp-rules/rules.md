Android App Developer ke liye Rules

Research date: 13 December 2026
Scope: India mein Google Play Store par publish hone wali Android apps

Sabse pehle ek important baat

Har app par har rule lagu nahi hota. Kuch rules lagbhag sabhi Play Store apps par lagu hote hain, jaise Privacy Policy aur Data Safety declaration. Kuch rules tabhi lagu hote hain jab app mein login, payment, user posts, chat, location, AI, lending ya shopping jaise features hon.

Isliye neeche rules ko 3 parts mein rakha gaya hai:

1. Aam taur par sabhi apps ke liye zaroori rules.
2. Sirf specific features ya app categories ke liye rules.
3. 2027 mein lagu hone wale naye rules.

---

PART 1 — Aam taur par sabhi Google Play apps ke liye rules

Rule kya hai? (Describe karke likho)| Rule ke hisaab se app mein kya karna hoga?| Kis type ya category ke app ke liye hai?| App mein kya hone par rule follow karna hoga?
1. Privacy Policy — User ki personal information kaise collect, use, store aur share hoti hai, iska explanation.| Ek proper Privacy Policy banani hogi. Ismein batana hoga ki kaunsa data collect hota hai, kis purpose se, kiske saath share hota hai, kitne samay tak rakha jata hai aur user contact kaise kar sakta hai. Policy ka public website link app aur Play Store listing mein dena hoga.| Sabhi Google Play apps.| Har app mein Privacy Policy deni hogi, chahe app personal data collect na karti ho.
2. Data Safety Section — Google ko batana ki app user ka data kaise handle karti hai.| Play Console mein Data Safety form sahi-sahi fill karna hoga. App ke saath SDKs aur third-party libraries jo data collect karti hain, unka data bhi declare karna hoga.| Sabhi Google Play apps.| App Play Store par publish karni ho.
3. User Data Protection — User ke personal aur sensitive data ko surakshit rakhna.| Data ko secure connection (HTTPS) se transfer karna hoga. Access control, encryption aur doosre suitable security measures rakhne honge. User data ko unauthorized tareeke se access ya sell nahi karna chahiye.| User data handle karne wali apps.| App email, phone number, photos, files, location ya doosra personal data handle karti ho.
4. Clear Disclosure aur Consent — User ko batana ki app uska data kyun use kar rahi hai.| Jab app aisa data access ya collect kare jo user ko normally expected na ho, tab app ke andar clear notice dikhana hoga. User se affirmative action ke through consent lena hoga. Pehle se selected checkbox consent nahi maana jayega.| Data collect ya access karne wali apps.| App background location, sensitive information ya unexpected data collection karti ho.
5. Account Deletion — User ko apna account aur associated data delete karne ka option dena.| App ke andar account delete karne ka option dena hoga. Saath hi ek external webpage par deletion request karne ka option bhi dena hoga aur uska link Play Console mein submit karna hoga. Sirf account ko freeze karna kaafi nahi hai. Legal ya security reason se kuch data rakhna zaroori ho to uski information deni hogi.| Login/account creation wali apps.| User app ke andar account bana sakta ho.
6. Permissions Policy — App ko sirf zaroori permissions maangni chahiye.| Camera, microphone, contacts, location aur files ki permission tab maangni chahiye jab us feature ki zaroorat ho. Permission maangne se pehle user ko reason samjhana chahiye.| Android apps jo device permissions use karti hain.| App camera, microphone, contacts, location, SMS, call logs ya files access karti ho.
7. App Content Declaration — Play Console mein app ke features aur content ki sahi information dena.| Ads, target audience, content rating aur sensitive permissions ke declarations sahi fill karne honge. Reviewer ko app check karne ke liye login ya demo instructions ki zaroorat ho to deni hongi.| Sabhi Play Store developers.| App ko Google Play par publish ya update karna ho.
8. Target Android API — App ko naye Android version ke liye compatible aur secure rakhna.| Google Play ki target API requirement ke hisaab se app ko update karna hoga. 31 August 2026 se normal new apps aur updates ke liye Android 16 / API 36 ya usse upar target karna zaroori hai.| Google Play par publish hone wali normal Android apps.| App ko publish ya update karna ho. Kuch device categories ke alag requirements hain.
9. Misleading Information aur Malware — App ko user ko dhokha nahi dena chahiye aur harmful software nahi hona chahiye.| App ke features, naam, icon aur description sach hone chahiye. Hidden harmful functionality, malware, impersonation aur deceptive behaviour nahi hona chahiye.| Sabhi Google Play apps.| App Play Store par publish ho.
10. Ads Policy — App mein dikhaye jaane wale advertisements ko Google Play policies follow karni hongi.| Ads ko app ke content rating ke anuroop rakhna hoga. Fake system buttons, misleading ads aur zabardasti ad-click jaise designs nahi hone chahiye.| Ad-supported apps.| App mein banner, native, interstitial ya kisi bhi tarah ke ads hon.
11. Subscription Transparency — Subscription ki payment aur renewal details user ko pehle se batani hongi.| Price, billing cycle, automatic renewal, cancellation aur important restrictions clear dikhane honge. User ko pata hona chahiye ki subscription lene ke baad kitna charge lagega.| Subscription-based apps.| App paid membership, monthly/yearly plan ya recurring payment offer karti ho.
12. Google Play Billing — Play Store par beche jaane wale digital products aur services ke payment ke rules.| Google Play Billing use karna pad sakta hai. India mein eligible apps ke liye alternative billing programs bhi hain, jinmein additional requirements hoti hain.| Digital products aur subscriptions bechne wali apps.| App ke andar digital content, premium features ya subscription becha jata ho. Physical goods/services ke rules alag ho sakte hain.

Google Play sources: Privacy Policy, Data Safety, account deletion aur data disclosure requirements Google Play Developer policies mein diye gaye hain.
Google Play ki current policy page 9 December 2026 se effective policy update dikhati hai.
Target API aur subscription requirements ke liye Google Play ki requirements dekhein.

---

PART 2 — India DPDP Act aur DPDP Rules

DPDP ka full form: Digital Personal Data Protection.

Yeh India ka personal digital data protection law hai. Iska purpose hai ki app ya company user ka personal data bina proper information aur legal basis ke use na kare.

DPDP Act aur Rules 13 November 2025 ko notify hue, lekin inke alag-alag provisions alag dates par lagu ho rahe hain.

Rule kya hai? (Describe karke likho)| Rule ke hisaab se app mein kya karna hoga?| Kis type ya category ke app ke liye hai?| App mein kya hone par rule follow karna hoga?
1. Clear Privacy Notice — User ko batana ki uska personal data kyun liya ja raha hai.| Simple language mein batana hoga ki kaunsa personal data collect hoga aur kis purpose ke liye use hoga. User ko consent withdraw karne, rights use karne aur complaint karne ka tareeka batana hoga.| India mein users ko service dene wali personal-data-processing apps.| App digital personal data collect ya process karti ho.
2. Consent — User ki permission clear aur specific honi chahiye.| Consent free, informed, specific, unconditional aur clear affirmative action se milna chahiye. Sirf utna data collect karein jo bataye gaye purpose ke liye zaroori ho.| Personal data process karne wali apps.| App consent ke basis par user data process karti ho.
3. Consent Withdrawal — User apna diya hua consent wapas le sakta hai.| App mein consent withdraw karne ka simple tareeka dena hoga. Consent wapas lene ke baad us purpose ke liye data processing rokni hogi, jab tak kisi law ke tahat processing zaroori na ho.| Consent-based data processing wali apps.| User ne kisi purpose ke liye consent diya ho.
4. User Data Rights — User ko apne data par kuch rights milte hain.| User ko data ki information/summary, correction, completion, update aur applicable cases mein erasure ka option dena hoga. User grievance bhi raise kar sake.| DPDP Act ke under covered apps aur organizations.| DPDP Act ke main provisions 13 May 2027 se lagu honge.
5. Data Security — User data ko unauthorized access, loss ya misuse se bachana.| Suitable security measures rakhne honge, jaise encryption, access control, monitoring, logs aur backup. Data processor ke saath security safeguards wale contract bhi zaroori honge.| Covered Data Fiduciaries aur unke data processors.| App ya company personal data process karti ho.
6. Data Breach Reporting — Personal data leak ya breach hone par action lena.| Affected users ko bina unnecessary delay ke breach ki information deni hogi. Data Protection Board ko bhi notify karna hoga; detailed information generally 72 hours ke andar deni hoti hai, subject to applicable requirements.| DPDP ke under covered organizations.| App/company ke paas processed personal data ka breach ho.
7. Data Retention aur Erasure — Data ko hamesha ke liye store nahi karna chahiye.| Purpose khatam hone aur legal retention ki zaroorat na hone par applicable rules ke hisaab se personal data delete karna hoga. Kuch specified categories ke liye inactivity-based deletion aur advance notice ki requirements hain.| Covered apps; exact retention requirement app ki category aur purpose par depend karegi.| App user data store karti ho aur us data ko rakhne ka purpose khatam ho gaya ho.
8. Contact Details aur Grievance — User ko privacy-related complaint karne ke liye contact milna chahiye.| Website/app par applicable business contact details aur privacy-related query/complaint ka contact dena hoga. Significant Data Fiduciary ke liye additional DPO requirements hain.| DPDP ke under covered organizations.| App personal data process karti ho.
9. Children’s Data — 18 saal se kam age ke users ke personal data ke liye extra protection.| Applicable cases mein parent ya lawful guardian ki verifiable consent leni hogi. Children ki tracking, behavioural monitoring aur targeted advertising par restrictions hain. Law mein specified exemptions bhi hain.| Children ko service dene wali apps ya jinmein under-18 users ka data process hota hai.| App ko pata ho, ya applicable rules ke hisaab se, user child hai aur uska personal data process ho raha ho.
10. Data Processor Responsibility — Third-party company ko data processing dene par bhi responsibility hoti hai.| Hosting provider, analytics provider ya doosre processor ke saath appropriate contract aur security safeguards hone chahiye.| Third-party service/SDK use karne wali apps aur organizations.| App ka user data kisi third-party service ko process karne ke liye diya jata ho.

DPDP ki important dates

Date| Kya lagu hoga?
13 November 2025| DPDP Act aur Rules ke kuch initial provisions lagu hue.
13 November 2026| DPDP Rules ka Rule 4, jo Consent Manager registration se sambandhit hai, lagu hua. Yeh normal app signup ka mandatory field nahi hai.
13 May 2027| DPDP Act ke main data-protection obligations aur user rights wale provisions aur Rules ke bade hissa lagu honge.

Bahut important: DPDP ke main obligations ki date 13 May 2027 hai, 13 November 2027 nahi. DPDP Rules mein security, breach notification, children aur contact details jaise provisions bhi diye gaye hain.

DPDP mein child kaun hai?

India ke DPDP Act mein 18 saal se kam age ka person child maana gaya hai. Isliye children ka data process karne wali apps ko parental consent aur child-protection requirements par dhyan dena hoga. Lekin iska matlab yeh nahi ki har app ko har user se Aadhaar ya full date of birth lena hi padega.

---

PART 3 — Sirf specific app features ke liye additional rules

Rule kya hai? (Describe karke likho)| Rule ke hisaab se app mein kya karna hoga?| Kis type ya category ke app ke liye hai?| App mein kya hone par rule follow karna hoga?
1. User Generated Content (UGC) — Users app mein posts, photos, videos ya comments share kar sakte hain.| User ko content upload karne se pehle applicable Terms/User Policy accept karwani hogi. Prohibited content define karna, moderation, report aur block features dene honge.| Social media, community, forum, content-sharing apps.| Users ek-doosre ko content dikha ya share kar sakte hon.
2. Messaging aur Chat Safety — Users doosre users ko message bhej sakte hain.| Applicable cases mein user ko block aur complaint/report ka option dena hoga.| Chat, social networking aur messaging apps.| App mein user-to-user messaging ya interaction ho.
3. AI-Generated Content — AI user ke liye text, image, audio ya video create karti hai.| Harmful ya prohibited content ko rokne ke liye safeguards rakhne honge. Google Play policy ke hisaab se AI-generated content ko report/flag karne ka in-app option dena hoga.| AI chatbot, image generator, video generator aur AI content apps.| App generative AI ke through content banati ho.
4. Children / Families Policy — Bachchon ko target karne wali apps ke liye extra Play Store restrictions.| Play Console mein target age group sahi declare karna hoga. Children ke data, ads, SDKs aur content par Families Policy follow karni hogi.| Kids learning, children games aur family apps.| App ki target audience mein children include hon.
5. Location Permission — User ki location access karna.| Location access app ke core feature ke liye zaroori hona chahiye. User ko reason aur suitable permission prompt dena hoga. Background location ke liye stronger justification aur consent requirements hain.| Navigation, delivery, maps aur location-based apps.| App precise ya background location access karti ho.
6. Contacts Permission — Phonebook ke contacts access karna.| Contacts permission sirf genuine core feature ke liye use karein. Jahan possible ho, Android Contact Picker ka use karein.| Contact sync, messaging aur social apps.| App phone ke contacts ko read ya manage karna chahti ho.
7. SMS / Call Logs — SMS aur call history access karna.| Google Play in permissions ko heavily restrict karta hai. Aam taur par default SMS, Phone ya Assistant app jaise eligible core-use cases hi in permissions ko le sakte hain.| Default dialer, SMS ya assistant apps.| App SMS ya call logs access karna chahti ho.
8. E-commerce Rules — App ke through goods ya services kharidna aur bechna.| Seller/business details, price, refund/cancellation information aur grievance contact clear dena hoga. Consumer complaints ke liye applicable timelines follow karni hongi.| Shopping, marketplace aur e-commerce apps.| App consumers ko online goods/services sell ya purchase karne deti ho.
9. Digital Lending Rules — App ke through loan apply ya loan service milti hai.| Regulated lender ki details, loan terms, Key Fact Statement, grievance contact aur required disclosures dene honge. Data collection need-based aur consent-based hona chahiye. Contacts, call logs aur files jaise data ka access restricted hai.| Digital lending apps aur regulated lenders ke Lending Service Providers.| App loan apply, loan processing ya digital lending service provide karti ho.
10. Cyber Incident Reporting (CERT-In) — Cyber security incident ko report aur logs maintain karne ke rules.| Covered organizations ko specified cyber incidents CERT-In ko generally 6 hours ke andar report karne hote hain. Relevant ICT system logs ko 180 days tak India mein securely maintain karna hota hai.| Covered service providers, intermediaries, data centres, body corporates aur other entities.| App ka operator CERT-In Directions ke scope mein aata ho. Yeh backend/company responsibility hai, signup field nahi.

Sources: UGC aur AI content ke liye Google Play policies.
Children, ads aur sensitive permissions ke liye Google Play Families aur permission policies.
Digital lending aur CERT-In requirements ke liye RBI aur CERT-In ki official directions.

---

PART 4 — 2027 mein Google Play Store par aane wale rules

Yeh Google Play ke announced future changes hain. Har change har app par automatically apply nahi hota; API version, feature aur app category check karni hogi.

Rule kya hai? (Describe karke likho)| Rule ke hisaab se app mein kya karna hoga?| Kis type ya category ke app ke liye hai?| App mein kya hone par rule follow karna hoga?
1. Android Location Button — 27 January 2027| Android 17 / API 37 target karne wali apps mein one-time ya infrequent location request ke liye Android Location Button ka use karna hoga. Fine location access ke liye Play Console declaration/reason ki requirement bhi ho sakti hai.| Location-based apps.| App Android 17 / API 37 target karti ho aur location access use karti ho.
2. Memory aur DEX Optimization — 15 February 2027| Eligible apps ko Google ke memory-use aur DEX optimization requirements follow karne honge. Kuch apps ke liye code shrinking, obfuscation aur optimization coverage ki minimum requirement hogi.| Games aur eligible Android apps.| App Google Play ke specified eligibility aur size/metrics criteria mein aati ho.
3. Restore Credentials — April 2027| Naye device par app restore hone par user ko sign-in restore karne ke liye Zero-Tap Sign-In Restore Credentials API support karna hoga.| Sign-in/account wali apps.| App mein optional ya mandatory login ho aur app user ke naye device par restore hoti ho.
4. AppFunctions Safety — 14 April 2027| AppFunctions ko AI agents ko mislead/manipulate karne, security controls bypass karne ya doosri apps ke kaam mein interference karne ke liye use nahi karna hoga.| Android AppFunctions use karne wali apps.| App Android AppFunctions expose ya use karti ho.
5. Manage Contacts Permission — 25 August 2027| Android 17 / API 37+ ya applicable target requirements ke under broad contacts access ke liye restrictions aur declaration requirements hain. Jahan possible ho, scoped platform options use karne honge.| Contacts-related apps.| App contacts ko manage ya broadly access karti ho.
6. Local Network Permission — 25 August 2027| Local network access ko app ke core function tak limit karna hoga aur applicable declaration requirements follow karni hongi. Jahan platform picker kaafi ho, uska use karna hoga.| Local network, smart-device aur device-discovery apps.| App local Wi-Fi/network par devices discover ya access karti ho.

Google Play 2027 sources:

---

PART 5 — 2027 DPDP Rules ke liye developer ko kya prepare karna chahiye?

13 May 2027 se DPDP ke main provisions lagu hone wale hain. Developer ko app ke backend aur user-facing screens dono prepare karne chahiye.

Rule kya hai?| App mein kya karna hoga?| Kis type ki app ke liye hai?| App mein kya hone par follow karna hoga?
Clear Data Notice| Signup ya data collection ke samay simple language mein data aur uske purpose ki information deni hogi.| Personal data process karne wali apps.| User ka digital personal data collect hota ho.
Separate Purpose-based Consent| Zaroori aur optional data purposes ko clearly separate karna hoga. Marketing consent ko mandatory signup consent mein chupana nahi chahiye.| Consent-based processing wali apps.| App alag-alag purposes ke liye data use karti ho.
Withdraw Consent Option| Settings ya privacy section mein consent withdraw karne ka simple option dena hoga.| Consent-based processing wali apps.| User ne consent diya ho.
Correction aur Erasure| User ko applicable cases mein personal data correct/update aur erase karne ka request option dena hoga.| Covered apps.| User apne data par DPDP rights use karna chahe.
Grievance Mechanism| Privacy complaint ke liye contact aur complaint process dena hoga.| Covered organizations.| User privacy-related complaint kar sakta ho.
Child Data Protection| Applicable situations mein parental consent verify karne ke liye system rakhna hoga.| Under-18 users ka data process karne wali apps.| App child ka personal data process karti ho aur exemption applicable na ho.
Data Breach Process| Breach detect, investigate, affected users ko inform aur Board ko notify karne ka process banana hoga.| Covered organizations.| Personal data breach ho.

Note: DPDP ke ye requirements sirf signup screen ka kaam nahi hain. Inke liye backend, database, privacy settings, customer support aur data deletion process bhi banana hoga.

---

PART 6 — App ke Sign-up Screen par kya-kya hona chahiye?

Yeh ek general-purpose app ka practical example hai. Har field har app ke liye mandatory nahi hai.

Sign-up screen par kya hona chahiye?| Kya zaroori hai?| Kis purpose ke liye hai?
Email Address| Tabhi mandatory rakhein jab account banane ya service dene ke liye zaroori ho.| Login, account recovery aur communication.
Mobile Number| Har app ke liye compulsory nahi. Zaroorat hone par hi lein.| OTP verification ya service-related communication.
Password / Passkey| Password-based login ho to secure authentication system rakhein.| Account security.
Username| Optional ho sakta hai.| User ki public identity.
Full Name| Sirf tab mandatory karein jab app ke actual function ko zaroorat ho.| Profile ya service delivery.
Date of Birth / Age| Har app mein compulsory nahi. Age-related service ya child protection ke liye zaroorat hone par use karein.| Age eligibility aur applicable child-safety requirements.
Privacy Policy Link| Play Store apps ke liye Privacy Policy dena zaroori hai.| User ko data handling samjhana.
Terms and Conditions Link| App ke rules aur user responsibilities explain karne ke liye. UGC apps mein upload se pehle applicable user policy accept karwana zaroori hai.| App use ke rules.
Privacy/Data Consent| Consent required ho to specific purpose ke saath clear action lena hoga.| User ke personal data processing ki permission.
Marketing Consent| Optional use ke liye separate aur non-preselected option rakhein.| Promotional email, SMS ya notifications.
Help / Privacy Contact| User ko support ya privacy complaint ka tareeka milna chahiye.| Complaint aur assistance.
Account Delete Option| Account creation wali Play apps mein in-app aur external deletion request ka option dena hota hai.| User apna account delete kar sake.

Ek simple signup screen ka example

Create Your Account

- Email Address
- Password
- Confirm Password
- Username (Optional)

Privacy information:

- Privacy Policy
- Terms and Conditions

Consent:

- [ ] Main diye gaye Terms and Conditions se agree karta/karti hoon.
- [ ] Main samajhta/samajhti hoon ki mera data Privacy Policy ke hisaab se process hoga.
- [ ] Main promotional messages receive karna chahta/chahti hoon. (Optional)

Button: Create Account

Yeh sirf example hai. Consent ke liye har checkbox ko isi tarah rakhna kanooni roop se har app ke liye compulsory nahi hai. Actual consent notice mein purpose aur data clearly explain hona chahiye.

---

PART 7 — Kaunsi cheezein har app ke signup mein compulsory nahi hain?

Field| Kya har app mein compulsory hai?| Kab zaroorat ho sakti hai?
Aadhaar Number| Nahi| Specific regulated KYC ya legally required service mein.
PAN Number| Nahi| Specific financial, tax ya regulated service mein.
Full Date of Birth| Nahi| Age eligibility ya child-protection requirement hone par.
Home Address| Nahi| Delivery, billing ya address-dependent service mein.
Contacts Permission| Nahi| Contacts app ka core feature ho aur permission policy allow kare.
Location Permission| Nahi| Location-based feature ke liye zaroori ho.
Camera Permission| Nahi| Photo, video, scanning ya camera feature use karne par.
Microphone Permission| Nahi| Voice recording, calling ya audio feature use karne par.
Phone Number| Har app ke liye nahi| Service ko mobile verification ya communication ki actual zaroorat ho.

Main principle: Jitna data app ke function ke liye sach mein zaroori hai, utna hi collect karein. Sirf isliye Aadhaar, PAN, contacts ya location na maangein ki doosri apps maangti hain.

---

PART 8 — Developer ke liye final checklist

App ko Play Store par publish karne se pehle yeh checklist check karein:

App aur Google Play

- [ ] Privacy Policy ka public link hai.
- [ ] Play Console ka Data Safety form sahi fill hai.
- [ ] Ads declaration sahi hai.
- [ ] Target audience aur content rating sahi hai.
- [ ] Target API requirement poori hai.
- [ ] Sensitive permissions ka proper use aur declaration hai.
- [ ] App misleading ya harmful behaviour nahi karti.
- [ ] Login required hone par reviewer ke liye working demo access hai.

User account aur privacy

- [ ] Sirf necessary signup fields liye ja rahe hain.
- [ ] Data collection ka purpose explain hota hai.
- [ ] Required consent clear tareeke se liya jata hai.
- [ ] Optional marketing consent alag hai.
- [ ] Privacy contact/support available hai.
- [ ] Account deletion ka in-app option hai.
- [ ] External account deletion webpage ka link available hai.
- [ ] User data security aur deletion process bana hua hai.

DPDP preparation

- [ ] Personal data ka record/map bana hua hai.
- [ ] Third-party SDKs ki data collection check ki gayi hai.
- [ ] Clear Privacy Notice ready hai.
- [ ] Consent withdrawal ka process hai.
- [ ] User data correction aur deletion requests ka process hai.
- [ ] Data breach response process ready hai.
- [ ] Under-18 users ke liye applicable safeguards hain.

Feature-specific

- [ ] User posts/comments hain to moderation, report aur block features.
- [ ] Chat hai to applicable block/report features.
- [ ] AI content hai to content safety aur in-app reporting.
- [ ] Shopping hai to e-commerce consumer requirements.
- [ ] Loan service hai to RBI digital lending requirements.
- [ ] Location/contacts use hain to relevant Android permissions aur declarations.

---

Final conclusion

Ek normal Android app ke liye sabse important kaam hain: Privacy Policy, Data Safety declaration, secure data handling, necessary permissions, transparent data collection aur account deletion facility.

13 May 2027 DPDP ke main provisions ke liye important date hai. Isliye developer ko abhi se Privacy Notice, consent management, user-data rights, deletion aur breach-handling process prepare kar lena chahiye.

Yeh India + Google Play ka broad developer checklist hai, har sector ke sabhi laws ki legal opinion ya guarantee nahi. Finance, health, gaming, e-commerce aur doosre regulated sectors mein additional rules ho sakte hain.￼EnterAndroid App Developer ke liye Rules

Research date: 13 December 2026
Scope: India mein Google Play Store par publish hone wali Android apps

Sabse pehle ek important baat

Har app par har rule lagu nahi hota. Kuch rules lagbhag sabhi Play Store apps par lagu hote hain, jaise Privacy Policy aur Data Safety declaration. Kuch rules tabhi lagu hote hain jab app mein login, payment, user posts, chat, location, AI, lending ya shopping jaise features hon.

Isliye neeche rules ko 3 parts mein rakha gaya hai:

1. Aam taur par sabhi apps ke liye zaroori rules.
2. Sirf specific features ya app categories ke liye rules.
3. 2027 mein lagu hone wale naye rules.

---

PART 1 — Aam taur par sabhi Google Play apps ke liye rules

Rule kya hai? (Describe karke likho)| Rule ke hisaab se app mein kya karna hoga?| Kis type ya category ke app ke liye hai?| App mein kya hone par rule follow karna hoga?
1. Privacy Policy — User ki personal information kaise collect, use, store aur share hoti hai, iska explanation.| Ek proper Privacy Policy banani hogi. Ismein batana hoga ki kaunsa data collect hota hai, kis purpose se, kiske saath share hota hai, kitne samay tak rakha jata hai aur user contact kaise kar sakta hai. Policy ka public website link app aur Play Store listing mein dena hoga.| Sabhi Google Play apps.| Har app mein Privacy Policy deni hogi, chahe app personal data collect na karti ho.
2. Data Safety Section — Google ko batana ki app user ka data kaise handle karti hai.| Play Console mein Data Safety form sahi-sahi fill karna hoga. App ke saath SDKs aur third-party libraries jo data collect karti hain, unka data bhi declare karna hoga.| Sabhi Google Play apps.| App Play Store par publish karni ho.
3. User Data Protection — User ke personal aur sensitive data ko surakshit rakhna.| Data ko secure connection (HTTPS) se transfer karna hoga. Access control, encryption aur doosre suitable security measures rakhne honge. User data ko unauthorized tareeke se access ya sell nahi karna chahiye.| User data handle karne wali apps.| App email, phone number, photos, files, location ya doosra personal data handle karti ho.
ar Disclosure aur Consent — User ko batana ki app uska data kyun use kar rahi hai.| Jab app aisa data access ya collect kare jo user ko normally expected na ho, tab app ke andar clear notice dikhana hoga. User se affirmative action ke through consent lena hoga. Pehle se selected checkbox consent nahi maana jayega.| Data collect ya access karne wali apps.| App background location, sensitive information ya unexpected data collection karti ho.
5. Account Deletion — User ko apna account aur associated data delete karne ka option dena.| App ke andar account delete karne ka option dena hoga. Saath hi ek external webpage par deletion request karne ka option bhi dena hoga aur uska link Play Console mein submit karna hoga. Sirf account ko freeze karna kaafi nahi hai. Legal ya security reason se kuch data rakhna zaroori ho to uski information deni hogi.| Login/account creation wali apps.| User app ke andar account bana sakta ho.
6. Permissions Policy — App ko sirf zaroori permissions maangni chahiye.| Camera, microphone, contacts, location aur files ki permission tab maangni chahiye jab us feature ki zaroorat ho. Permission maangne se pehle user ko reason samjhana chahiye.| Android apps jo device permissions use karti hain.| App camera, microphone, contacts, location, SMS, call logs ya files access karti ho.
7. App Content Declaration — Play Console mein app ke features aur content ki sahi information dena.| Ads, target audience, content rating aur sensitive permissions ke declarations sahi fill karne honge. Reviewer ko app check karne ke liye login ya demo instructions ki zaroorat ho to deni hongi.| Sabhi Play Store developers.| App ko Google Play par publish ya update karna ho.
8. Target Android API — App ko naye Android version ke liye compatible aur secure rakhna.| Google Play ki target API requirement ke hisaab se app ko update karna hoga. 31 August 2026 se normal new apps aur updates ke liye Android 16 / API 36 ya usse upar target karna zaroori hai.| Google Play par publish hone wali normal Android apps.| App ko publish ya update karna ho. Kuch device categories ke alag requirements hain.
9. Misleading Information aur Malware — App ko user ko dhokha nahi dena chahiye aur harmful software nahi hona chahiye.| App ke features, naam, icon aur description sach hone chahiye. Hidden harmful functionality, malware, impersonation aur deceptive behaviour nahi hona chahiye.| Sabhi Google Play apps.| App Play Store par publish ho.
10. Ads Policy — App mein dikhaye jaane wale advertisements ko Google Play policies follow karni hongi.| Ads ko app ke content rating ke anuroop rakhna hoga. Fake system buttons, misleading ads aur zabardasti ad-click jaise designs nahi hone chahiye.| Ad-supported apps.| App mein banner, native, interstitial ya kisi bhi tarah ke ads hon.
11. Subscription Transparency — Subscription ki payment aur renewal details user ko pehle se batani hongi.| Price, billing cycle, automatic renewal, cancellation aur important restrictions clear dikhane honge. User ko pata hona chahiye ki subscription lene ke baad kitna charge lagega.| Subscription-based apps.| App paid membership, monthly/yearly plan ya recurring payment offer karti ho.
12. Google Play Billing — Play Store par beche jaane wale digital products aur services ke payment ke rules.| Google Play Billing use karna pad sakta hai. India mein eligible apps ke liye alternative billing programs bhi hain, jinmein additional requirements hoti hain.| Digital products aur subscriptions bechne wali apps.| App ke andar digital content, premium features ya subscription becha jata ho. Physical goods/services ke rules alag ho sakte hain.

Google Play sources: Privacy Policy, Data Safety, account deletion aur data disclosure requirements Google Play Developer policies mein diye gaye hain.
Google Play ki current policy page 9 December 2026 se effective policy update dikhati hai.
Target API aur subscription requirements ke liye Google Play ki requirements dekhein.

---

PART 2 — India DPDP Act aur DPDP Rules

DPDP ka full form: Digital Personal Data Protection.

Yeh India ka personal digital data protection law hai. Iska purpose hai ki app ya company user ka personal data bina proper information aur legal basis ke use na kare.

DPDP Act aur Rules 13 November 2025 ko notify hue, lekin inke alag-alag provisions alag dates par lagu ho rahe hain.

Rule kya hai? (Describe karke likho)| Rule ke hisaab se app mein kya karna hoga?| Kis type ya category ke app ke liye hai?| App mein kya hone par rule follow karna hoga?
1. Clear Privacy Notice — User ko batana ki uska personal data kyun liya ja raha hai.| Simple language mein batana hoga ki kaunsa personal data collect hoga aur kis purpose ke liye use hoga. User ko consent withdraw karne, rights use karne aur complaint karne ka tareeka batana hoga.| India mein users ko service dene wali personal-data-processing apps.| App digital personal data collect ya process karti ho.
2. Consent — User ki permission clear aur specific honi chahiye.| Consent free, informed, specific, unconditional aur clear affirmative action se milna chahiye. Sirf utna data collect karein jo bataye gaye purpose ke liye zaroori ho.| Personal data process karne wali apps.| App consent ke basis par user data process karti ho.
3. Consent Withdrawal — User apna diya hua consent wapas le sakta hai.| App mein consent withdraw karne ka simple tareeka dena hoga. Consent wapas lene ke baad us purpose ke liye data processing rokni hogi, jab tak kisi law ke tahat processing zaroori na ho.| Consent-based data processing wali apps.| User ne kisi purpose ke liye consent diya ho.
4. User Data Rights — User ko apne data par kuch rights milte hain.| User ko data ki information/summary, correction, completion, update aur applicable cases mein erasure ka option dena hoga. User grievance bhi raise kar sake.| DPDP Act ke under covered apps aur organizations.| DPDP Act ke main provisions 13 May 2027 se lagu honge.
5. Data Security — User data ko unauthorized access, loss ya misuse se bachana.| Suitable security measures rakhne honge, jaise encryption, access control, monitoring, logs aur backup. Data processor ke saath security safeguards wale contract bhi zaroori honge.| Covered Data Fiduciaries aur unke data processors.| App ya company personal data process karti ho.
6. Data Breach Reporting — Personal data leak ya breach hone par action lena.| Affected users ko bina unnecessary delay ke breach ki information deni hogi. Data Protection Board ko bhi notify karna hoga; detailed information generally 72 hours ke andar deni hoti hai, subject to applicable requirements.| DPDP ke under covered organizations.| App/company ke paas processed personal data ka breach ho.
7. Data Retention aur Erasure — Data ko hamesha ke liye store nahi karna chahiye.| Purpose khatam hone aur legal retention ki zaroorat na hone par applicable rules ke hisaab se personal data delete karna hoga. Kuch specified categories ke liye inactivity-based deletion aur advance notice ki requirements hain.| Covered apps; exact retention requirement app ki category aur purpose par depend karegi.| App user data store karti ho aur us data ko rakhne ka purpose khatam ho gaya ho.
8. Contact Details aur Grievance — User ko privacy-related complaint karne ke liye contact milna chahiye.| Website/app par applicable business contact details aur privacy-related query/complaint ka contact dena hoga. Significant Data Fiduciary ke liye additional DPO requirements hain.| DPDP ke under covered organizations.| App personal data process karti ho.
9. Children’s Data — 18 saal se kam age ke users ke personal data ke liye extra protection.| Applicable cases mein parent ya lawful guardian ki verifiable consent leni hogi. Children ki tracking, behavioural monitoring aur targeted advertising par restrictions hain. Law mein specified exemptions bhi hain.| Children ko service dene wali apps ya jinmein under-18 users ka data process hota hai.| App ko pata ho, ya applicable rules ke hisaab se, user child hai aur uska personal data process ho raha ho.
10. Data Processor Responsibility — Third-party company ko data processing dene par bhi responsibility hoti hai.| Hosting provider, analytics provider ya doosre processor ke saath appropriate contract aur security safeguards hone chahiye.| Third-party service/SDK use karne wali apps aur organizations.| App ka user data kisi third-party service ko process karne ke liye diya jata ho.

DPDP ki important dates

Date| Kya lagu hoga?
13 November 2025| DPDP Act aur Rules ke kuch initial provisions lagu hue.
13 November 2026| DPDP Rules ka Rule 4, jo Consent Manager registration se sambandhit hai, lagu hua. Yeh normal app signup ka mandatory field nahi hai.
13 May 2027| DPDP Act ke main data-protection obligations aur user rights wale provisions aur Rules ke bade hissa lagu honge.

Bahut important: DPDP ke main obligations ki date 13 May 2027 hai, 13 November 2027 nahi. DPDP Rules mein security, breach notification, children aur contact details jaise provisions bhi diye gaye hain.

DPDP mein child kaun hai?

India ke DPDP Act mein 18 saal se kam age ka person child maana gaya hai. Isliye children ka data process karne wali apps ko parental consent aur child-protection requirements par dhyan dena hoga. Lekin iska matlab yeh nahi ki har app ko har user se Aadhaar ya full date of birth lena hi padega.

---

PART 3 — Sirf specific app features ke liye additional rules

Rule kya hai? (Describe karke likho)| Rule ke hisaab se app mein kya karna hoga?| Kis type ya category ke app ke liye hai?| App mein kya hone par rule follow karna hoga?
1. User Generated Content (UGC) — Users app mein posts, photos, videos ya comments share kar sakte hain.| User ko content upload karne se pehle applicable Terms/User Policy accept karwani hogi. Prohibited content define karna, moderation, report aur block features dene honge.| Social media, community, forum, content-sharing apps.| Users ek-doosre ko content dikha ya share kar sakte hon.
2. Messaging aur Chat Safety — Users doosre users ko message bhej sakte hain.| Applicable cases mein user ko block aur complaint/report ka option dena hoga.| Chat, social networking aur messaging apps.| App mein user-to-user messaging ya interaction ho.
3. AI-Generated Content — AI user ke liye text, image, audio ya video create karti hai.| Harmful ya prohibited content ko rokne ke liye safeguards rakhne honge. Google Play policy ke hisaab se AI-generated content ko report/flag karne ka in-app option dena hoga.| AI chatbot, image generator, video generator aur AI content apps.| App generative AI ke through content banati ho.
4. Children / Families Policy — Bachchon ko target karne wali apps ke liye extra Play Store restrictions.| Play Console mein target age group sahi declare karna hoga. Children ke data, ads, SDKs aur content par Families Policy follow karni hogi.| Kids learning, children games aur family apps.| App ki target audience mein children include hon.
5. Location Permission — User ki location access karna.| Location access app ke core feature ke liye zaroori hona chahiye. User ko reason aur suitable permission prompt dena hoga. Background location ke liye stronger justification aur consent requirements hain.| Navigation, delivery, maps aur location-based apps.| App precise ya background location access karti ho.
6. Contacts Permission — Phonebook ke contacts access karna.| Contacts permission sirf genuine core feature ke liye use karein. Jahan possible ho, Android Contact Picker ka use karein.| Contact sync, messaging aur social apps.| App phone ke contacts ko read ya manage karna chahti ho.
7. SMS / Call Logs — SMS aur call history access karna.| Google Play in permissions ko heavily restrict karta hai. Aam taur par default SMS, Phone ya Assistant app jaise eligible core-use cases hi in permissions ko le sakte hain.| Default dialer, SMS ya assistant apps.| App SMS ya call logs access karna chahti ho.
8. E-commerce Rules — App ke through goods ya services kharidna aur bechna.| Seller/business details, price, refund/cancellation information aur grievance contact clear dena hoga. Consumer complaints ke liye applicable timelines follow karni hongi.| Shopping, marketplace aur e-commerce apps.| App consumers ko online goods/services sell ya purchase karne deti ho.
9. Digital Lending Rules — App ke through loan apply ya loan service milti hai.| Regulated lender ki details, loan terms, Key Fact Statement, grievance contact aur required disclosures dene honge. Data collection need-based aur consent-based hona chahiye. Contacts, call logs aur files jaise data ka access restricted hai.| Digital lending apps aur regulated lenders ke Lending Service Providers.| App loan apply, loan processing ya digital lending service provide karti ho.
10. Cyber Incident Reporting (CERT-In) — Cyber security incident ko report aur logs maintain karne ke rules.| Covered organizations ko specified cyber incidents CERT-In ko generally 6 hours ke andar report karne hote hain. Relevant ICT system logs ko 180 days tak India mein securely maintain karna hota hai.| Covered service providers, intermediaries, data centres, body corporates aur other entities.| App ka operator CERT-In Directions ke scope mein aata ho. Yeh backend/company responsibility hai, signup field nahi.

Sources: UGC aur AI content ke liye Google Play policies.
Children, ads aur sensitive permissions ke liye Google Play Families aur permission policies.
Digital lending aur CERT-In requirements ke liye RBI aur CERT-In ki official directions.

---

PART 4 — 2027 mein Google Play Store par aane wale rules

Yeh Google Play ke announced future changes hain. Har change har app par automatically apply nahi hota; API version, feature aur app category check karni hogi.

Rule kya hai? (Describe karke likho)| Rule ke hisaab se app mein kya karna hoga?| Kis type ya category ke app ke liye hai?| App mein kya hone par rule follow karna hoga?
1. Android Location Button — 27 January 2027| Android 17 / API 37 target karne wali apps mein one-time ya infrequent location request ke liye Android Location Button ka use karna hoga. Fine location access ke liye Play Console declaration/reason ki requirement bhi ho sakti hai.| Location-based apps.| App Android 17 / API 37 target karti ho aur location access use karti ho.
2. Memory aur DEX Optimization — 15 February 2027| Eligible apps ko Google ke memory-use aur DEX optimization requirements follow karne honge. Kuch apps ke liye code shrinking, obfuscation aur optimization coverage ki minimum requirement hogi.| Games aur eligible Android apps.| App Google Play ke specified eligibility aur size/metrics criteria mein aati ho.
3. Restore Credentials — April 2027| Naye device par app restore hone par user ko sign-in restore karne ke liye Zero-Tap Sign-In Restore Credentials API support karna hoga.| Sign-in/account wali apps.| App mein optional ya mandatory login ho aur app user ke naye device par restore hoti ho.
4. AppFunctions Safety — 14 April 2027| AppFunctions ko AI agents ko mislead/manipulate karne, security controls bypass karne ya doosri apps ke kaam mein interference karne ke liye use nahi karna hoga.| Android AppFunctions use karne wali apps.| App Android AppFunctions expose ya use karti ho.
5. Manage Contacts Permission — 25 August 2027| Android 17 / API 37+ ya applicable target requirements ke under broad contacts access ke liye restrictions aur declaration requirements hain. Jahan possible ho, scoped platform options use karne honge.| Contacts-related apps.| App contacts ko manage ya broadly access karti ho.
6. Local Network Permission — 25 August 2027| Local network access ko app ke core function tak limit karna hoga aur applicable declaration requirements follow karni hongi. Jahan platform picker kaafi ho, uska use karna hoga.| Local network, smart-device aur device-discovery apps.| App local Wi-Fi/network par devices discover ya access karti ho.

Google Play 2027 sources:

---

PART 5 — 2027 DPDP Rules ke liye developer ko kya prepare karna chahiye?

13 May 2027 se DPDP ke main provisions lagu hone wale hain. Developer ko app ke backend aur user-facing screens dono prepare karne chahiye.

Rule kya hai?| App mein kya karna hoga?| Kis type ki app ke liye hai?| App mein kya hone par follow karna hoga?
Clear Data Notice| Signup ya data collection ke samay simple language mein data aur uske purpose ki information deni hogi.| Personal data process karne wali apps.| User ka digital personal data collect hota ho.
Separate Purpose-based Consent| Zaroori aur optional data purposes ko clearly separate karna hoga. Marketing consent ko mandatory signup consent mein chupana nahi chahiye.| Consent-based processing wali apps.| App alag-alag purposes ke liye data use karti ho.
Withdraw Consent Option| Settings ya privacy section mein consent withdraw karne ka simple option dena hoga.| Consent-based processing wali apps.| User ne consent diya ho.
Correction aur Erasure| User ko applicable cases mein personal data correct/update aur erase karne ka request option dena hoga.| Covered apps.| User apne data par DPDP rights use karna chahe.
Grievance Mechanism| Privacy complaint ke liye contact aur complaint process dena hoga.| Covered organizations.| User privacy-related complaint kar sakta ho.
Child Data Protection| Applicable situations mein parental consent verify karne ke liye system rakhna hoga.| Under-18 users ka data process karne wali apps.| App child ka personal data process karti ho aur exemption applicable na ho.
Data Breach Process| Breach detect, investigate, affected users ko inform aur Board ko notify karne ka process banana hoga.| Covered organizations.| Personal data breach ho.

Note: DPDP ke ye requirements sirf signup screen ka kaam nahi hain. Inke liye backend, database, privacy settings, customer support aur data deletion process bhi banana hoga.

---

PART 6 — App ke Sign-up Screen par kya-kya hona chahiye?

Yeh ek general-purpose app ka practical example hai. Har field har app ke liye mandatory nahi hai.

Sign-up screen par kya hona chahiye?| Kya zaroori hai?| Kis purpose ke liye hai?
