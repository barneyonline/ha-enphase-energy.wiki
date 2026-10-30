<img src="images/banners/enphase-style/installer-access.png" alt="Installer Access banner" width="100%">

Some Enphase cloud features used by this integration require installer-level permissions, including Activation Grid Profile catalog browsing/apply, Export Limit controls, some installer diagnostics, and Microinverter Power/parameter telemetry. A homeowner account may continue to work for the rest of the integration and may receive a read-only Grid Profile label from Enlighten Settings while these installer-only features remain unavailable.

Enphase alone controls account roles and decides whether to grant installer access. Completing training does not guarantee approval, and the required courses, products, business status, and certification schemes vary by country and region. Only request access for a system you own or are legally authorised and qualified to service. Installer access does not replace electrical licensing, commissioning qualifications, local regulatory requirements, or product-specific certification.

In v5, enable these optional features under **Options -> Features -> Advanced Features** after access is available. They default off. The Enphase Cloud **Account access** sensor describes observed role flags; the relevant API must still confirm permission for each control. Export Limit also requires a supported single current gateway. See [Export Limit](Export-Limit).

## Suggested request process

1. Sign in to [Enphase University](https://university.enphase.com/my/) using the Enphase account associated with Enlighten. Depending on your region, Enphase may require an Enphase Installer Platform account or may need to link your existing account before the training catalogue is available.
2. Complete the current regional and product training required by Enphase. These may include **Enphase Energy System**, **IQ Energy Management**, IQ Battery, System Controller, design, commissioning, or their current regional equivalents.
3. Download the completion certificates from Enphase University.
4. Contact [Enphase Support](https://enphase.com/contact/support) using the official enquiry form, chat, or regional phone number.
5. Request **Installer Toolkit (ITK)**, **Enphase Installer App**, or **Self Installer access**, using the terminology applicable in your region.
6. Supply the information Enphase requests, which may include:
   - the email address registered to Enlighten and Enphase University;
   - the Enlighten Site ID for the system you are authorised to service;
   - the completed course names; and
   - certificates and any proof of qualification or authorisation requested by Enphase.
7. Wait for Enphase Support's decision. Support may request further training, a company or installer-platform account, a design review, or other region-specific information.
8. After approval, sign out and back in to Enphase, then reload this integration.
9. Confirm the installer-only features appear. They are still created only after the corresponding Enphase APIs confirm the required permission for that site.

## Suggested support request

> **Subject:** Request Installer Toolkit (ITK) / Self Installer access
>
> Please add Installer Toolkit (ITK) / Self Installer access to my existing Enlighten account. I have completed the applicable Enphase Energy System and IQ Energy Management training and have attached my certificates.
>
> Enlighten email: [your registered email]
>
> Site ID: [your site ID]
>
> Completed certifications: [course names]

Send certificates and account details only to Enphase through its official support channels. Never include credentials, certificates, Site IDs, serial numbers, or other private account material in public Home Assistant issues, logs, diagnostics, screenshots, or discussions.

## Official references

- [Enphase training and certification](https://enphase.com/installers/training-and-certifications)
- [Enphase University](https://university.enphase.com/my/)
- [Enphase Installer App training](https://enphase.com/installers/training/videos)
- [Enphase Support contact selector](https://enphase.com/contact/support)

Enphase describes its certifications as product-specific and notes that mandatory certifications unlock the corresponding installer-platform features. Enphase also identifies the Enphase Installer App as the former Installer Toolkit (ITK). The support form accepts the registered email address, Site ID, request details, and attachments. Enphase does not currently publish a single global policy guaranteeing Self Installer access after particular courses, so Support's response is authoritative.

## Related pages

- [Export Limit](Export-Limit)
- [Grid Profile Control](Grid-Profile-Control)
- [IQ Microinverters Power telemetry](IQ-Microinverters#installer-parameter-telemetry)
- [Enphase Cloud System Events](Enphase-Cloud#system-events-and-repairs)
- [Troubleshooting and Support](Troubleshooting-and-Support)
