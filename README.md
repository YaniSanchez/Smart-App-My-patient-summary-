
# MY Record | HL7 Break the Code

**Developer:** Yanisha Sanchez  
**Program:** Health Information Technology  
**College:** Guttman Community College  
**Semester:** Fall 2026

## Application Links

- [Launch MY Record](https://yanisanchez.github.io/Smart-App-My-patient-summary-/launch.html)
- [Application Homepage](https://yanisanchez.github.io/Smart-App-My-patient-summary-/)
- [GitHub Repository](https://github.com/YaniSanchez/Smart-App-My-patient-summary-/)

## How to Launch and Test the Application

- Sandbox: SMART Health IT R4
- Launch type: Patient standalone
- Client ID: my_web_app
- Redirect page: index.html
- Library: FHIR Client JavaScript 3.0.1

1. Open the Launch MY Record link above.
2. Select a sample patient in the SMART sandbox.
3. Complete the sign-in and authorization process.
4. Allow the sandbox to redirect you to MY Record.
5. Review the patient information and recent results.
6. Explore the Medications, Health Trends, Clinical Codes, and Timeline sections.
7. Select Share Summary and click Create Health Link.
8. Open the generated link or scan the QR code using a compatible device.

A successful launch displays the selected patient's demographic information and available clinical records.

## 1. Working Application and Purpose

MY Record is a patient-facing application designed to make health information more accessible, organized, and easier to understand.

As a Health Information Technology student with experience working in inpatient pharmacy and an interest in medical coding, I wanted to create an application that connects these areas while helping patients better understand their medical records.

My application expands on the original starter application by including:

- A redesigned patient dashboard
- Medication management with search and status filters
- Medication directions and order details
- Interactive health trend graphs
- A searchable clinical code explorer
- A chronological patient timeline
- International Patient Summary sharing
- SMART Health Link and QR code generation

## 2. FHIR Data Retrieval and Use

The application retrieves information from the SMART Health IT FHIR R4 sandbox.

The following FHIR resources are used:

| Resource | Purpose |
|---|---|
| Patient | Patient demographics |
| Condition | Diagnoses and medical history |
| AllergyIntolerance | Allergy information |
| MedicationRequest | Medication orders and directions |
| Immunization | Vaccination history |
| Observation | Vital signs, laboratory results, and health measurements |

The application uses the selected patient's ID to retrieve associated clinical information.

Example FHIR requests:

- GET Patient/{patientId}
- GET Condition?patient={patientId}
- GET AllergyIntolerance?patient={patientId}
- GET MedicationRequest?patient={patientId}
- GET Immunization?patient={patientId}
- GET Observation?patient={patientId}

The application uses client.patient.read() to retrieve patient demographics and client.request() to retrieve additional resources.

FHIR Bundle pagination is supported with defined page limits. Retrieved information is organized into the appropriate dashboard sections.

Clinical terminology systems include LOINC, SNOMED CT, RxNorm, CVX, and ICD classifications when available in the source data.

## 3. SMART Workflow and Authorization

MY Record uses a patient standalone SMART on FHIR launch.

The launch.html file constructs the SMART Health IT R4 sandbox issuer URL and initiates authorization using FHIR.oauth2.authorize().

### SMART Configuration

- Client ID: my_web_app
- Client type: Public browser-based client
- Issuer: SMART Health IT R4 simulated FHIR server
- Redirect URI: https://yanisanchez.github.io/Smart-App-My-patient-summary-/index.html

### Requested Scopes

- launch/patient
- openid
- fhirUser
- patient/Patient.read
- patient/AllergyIntolerance.read
- patient/Condition.read
- patient/MedicationRequest.read
- patient/Immunization.read
- patient/Observation.read

These scopes request patient context, identity information, and read-only access to the clinical resources needed by the application. Granted permissions may differ from requested permissions.

### Authorization Process

1. The patient opens launch.html.
2. The FHIR Client library discovers the SMART authorization configuration.
3. FHIR.oauth2.authorize() initiates authorization.
4. The patient signs in through the sandbox.
5. The authorization server redirects the browser to index.html.
6. FHIR.oauth2.ready() handles authorization completion and prepares the authenticated client.
7. The library handles the authorization-code and access-token exchange.
8. The application retrieves the selected patient's information using the authenticated client.

The client ID identifies the application and is not a password or access token. No private client secret is configured in the supplied launch code.

OAuth authorization is handled by the FHIR Client library rather than a manually implemented token exchange. PKCE behavior depends on the library and authorization server configuration.

## 4. Accurate and Understandable Information

MY Record is designed to present available health information without inventing missing clinical values.

The application:

- Displays "Not recorded" when information is unavailable.
- Notifies users when records may be incomplete.
- Displays recorded measurement values, units, and dates.
- Separates calculated LDL from direct LDL measurements.
- Separates measurements with different units in health trend graphs.
- Excludes cancelled and entered-in-error observations from selected result and trend calculations.
- Displays clinical codes from the original source without assigning new billing codes.
- Distinguishes medication order status from actual medication use.

The application is intended for educational purposes and does not provide medical advice or clinical recommendations.

## 5. Responsible Development

MY Record is an educational application that uses synthetic patient information from the SMART sandbox.

The application requests read-only FHIR permissions and does not modify the patient's source medical record.

Additional safeguards include:

- No private client secret configured in launch.html.
- Authorization handled through the FHIR Client library.
- Session storage cleared when signing out.
- Clinical information displayed as text rather than inserted as HTML.
- Randomly generated encryption keys for shared summaries.
- Warnings against sharing real patient information.

### Current Limitations

- Available information depends on the sandbox patient.
- Some records may be missing or incomplete.
- FHIR retrieval is subject to pagination limits.
- Some medication references may not contain complete names or directions.
- Medication order status does not confirm medication adherence.
- The shared summary contains selected records rather than the entire medical history.
- Full IPS standards conformance has not been formally validated.
- The application has not been evaluated for production clinical use.

## 6. Kill the Clipboard: IPS and SMART Health Links

MY Record supports the Kill the Clipboard initiative by demonstrating how patients can share selected health information digitally instead of repeatedly entering the same information on medical forms.

The application creates an International Patient Summary-style FHIR document containing available:

- Patient demographics
- Medical conditions
- Allergies
- Medication orders
- Immunizations
- Selected clinical observations

### Sharing Workflow

1. Retrieve patient information from the FHIR sandbox.
2. Assemble the selected information into a FHIR document Bundle.
3. Generate a random 256-bit encryption key.
4. Encrypt the document using AES-256-GCM through the JOSE library.
5. Upload the encrypted document to the Vaxx.link demonstration service.
6. Generate a SMART Health Link and QR code.
7. Open the link using a compatible viewer to retrieve and decrypt the summary.

The generated link and QR code provide a way for a recipient to access the shared summary.

Only synthetic patient information should be shared through this demonstration. Anyone with the generated link can access the shared summary.

### Future Improvements

I would like to expand MY Record by improving medication reference retrieval, validating the exported summary against the complete IPS specification, and exploring how standardized patient summaries could reduce repetitive data entry across healthcare organizations.

## Technologies Used

- HTML
- CSS
- JavaScript
- HL7 FHIR R4
- SMART on FHIR
- FHIR Client JavaScript
- International Patient Summary
- SMART Health Links
- JOSE encryption library
- QRCode.js
- GitHub Pages

## References

- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [SMART Health IT Sandbox](https://launch.smarthealthit.org/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/)

---

Developed by Yanisha Sanchez for the HL7 Break the Code Fall 2026 credential.
