# SkinWise

### Patient-Centered Skincare Education and Health Information

SkinWise is a patient-facing SMART on FHIR application that allows individuals to connect their electronic health records, review their health information, explore general skincare education, and create a shareable health summary.

The application runs as static files on GitHub Pages and connects to the SMART Health IT R4 sandbox, which provides synthetic patient records for testing.

**Live Application:** https://diya240406.github.io/SkinWise/

**GitHub Repository:** https://github.com/diya240406/SkinWise

**SMART Health IT Launch Website:** https://launch.smarthealthit.org/

---

## Launch instructions

| Item | Value |
|---|---|
| Application URL | https://diya240406.github.io/SkinWise/ |
| Sandbox | SMART Health IT R4 sandbox |
| FHIR version | R4 |
| Launch mode | Standalone patient launch |
| Client ID | `my_web_app` |
| Redirect URI | `https://diya240406.github.io/SkinWise/index.html` |
| Settings to enter | None. The SMART configuration is already included in `launch.html`. |

### Steps

1. Open the deployed SkinWise website: https://diya240406.github.io/SkinWise/
2. The application automatically redirects to `launch.html`, which starts the SMART authorization process.
3. The browser opens the SMART Health IT sandbox patient-login page.
4. Select a synthetic patient when prompted and complete the sandbox authorization.
5. The sandbox redirects the browser to the SkinWise `index.html` page.
6. SkinWise completes the authorization process and retrieves the selected patient's information.
7. The dashboard displays the patient's name, patient ID, health summary, and skincare education features.
8. Select one or more skin concerns and choose **View My Skincare Suggestions**.
9. Review the patient's conditions, allergies, medications, immunizations, and recent observations.
10. Select **Download FHIR Health Summary** to export the summary as a JSON file.
11. Select **Create Health Link** to generate an encrypted SMART Health Link and QR code.
12. Select **Copy Share Link** to copy the generated link.
13. Select **Sign Out** to end the current app session and return to the SMART launch.

If authentication fails, return to the application URL and restart the launch process.

---

## Requirement 1: Working app and clear purpose

**Who it is for:** Patients who want to access their connected health information and explore general skincare education.

**Problem:** Patients may have health information distributed across different parts of their electronic health records. SkinWise brings selected health information into one dashboard and provides a way to share a summary with another person or healthcare professional.

### What the user can do

- Connect to a patient record through SMART on FHIR authentication.
- View patient demographics, including name and patient ID.
- Retrieve and review conditions, allergies, medications, immunizations, and recent observations.
- Select skincare concerns, including acne, dryness, oiliness, dark spots, redness, and sensitivity.
- Receive general educational skincare suggestions based on the selected concerns.
- Download a FHIR document Bundle containing the retrieved health information.
- Generate an encrypted SMART Health Link.
- Display a QR code and copy the generated health link for sharing.
- Sign out of the application.

### Changes from the starter app

SkinWise was developed as a patient-facing application rather than a basic patient-record display. It combines SMART on FHIR authentication and FHIR resource retrieval with a skincare education dashboard, a downloadable health summary, and encrypted health information sharing.

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox  
**FHIR version:** R4  
**Data:** Synthetic patient information.

### Resources retrieved

| Resource | Request / method | Used for |
|---|---|---|
| Patient | `client.patient.read()` | Patient name and patient ID |
| Condition | `Condition?patient={id}&_count=20` | Displays recorded health conditions |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=20` | Displays recorded allergies |
| MedicationRequest | `MedicationRequest?patient={id}&_count=20` | Displays medication information |
| Immunization | `Immunization?patient={id}&_count=20` | Displays immunization information |
| Observation | `Observation?patient={id}&_count=20` | Displays recent observations |

The patient ID is obtained from the SMART patient context using `client.patient.id`.

The application uses the patient ID to retrieve the corresponding clinical resources. Each request is made through the authenticated FHIR client.

### How the resources relate

The Patient resource identifies the individual whose record is being accessed. Clinical resources such as Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation are associated with that patient through FHIR patient references.

SkinWise uses these relationships to retrieve information belonging to the selected patient and display it in separate sections of the dashboard.

### Code

The main FHIR retrieval functions are located in `index.html`:

- `loadSummary(client)` retrieves the patient and the five clinical resource categories.
- `search(client, type, patientId)` sends the FHIR resource requests.
- `showSummary(data)` displays the retrieved information.
- `fillList()` populates the dashboard sections.
- `formatName()` formats the patient's name.
- `codeText()`, `medicationName()`, and `resultLine()` format clinical resource information for display.

The requests use `_count=20`, meaning the application requests up to 20 resources per clinical resource category. Pagination is not currently implemented.

---

## Requirement 3: SMART workflow and settings

### Library

The application uses `fhirclient.js` version 3.0.1, loaded through jsDelivr.

### SMART configuration

| Component | Configuration in SkinWise |
|---|---|
| Launch type | Standalone patient launch |
| FHIR server base URL (`iss`) | `sandboxIss`, constructed in `launch.html` using the SMART Health IT R4 simulation endpoint and encoded launch options |
| Client ID | `my_web_app` |
| Redirect URI | `https://diya240406.github.io/SkinWise/index.html` |
| Authentication scopes | `launch/patient openid fhirUser` |
| Patient resource scope | `patient/Patient.read` |
| Clinical resource scopes | `patient/Condition.read patient/AllergyIntolerance.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` |

### Starting authorization

The `launch.html` file calls:

`FHIR.oauth2.authorize()`

It passes the client ID, requested scopes, redirect URI, and FHIR server issuer (`iss`) to the SMART client library.

The authorization process redirects the user to the SMART Health IT sandbox, where the patient can be selected and authorization can be completed.

### Completing authorization

After authorization, the sandbox redirects the browser to `index.html`.

The application calls:

`FHIR.oauth2.ready()`

The SMART client library completes the authorization-code workflow and returns an authenticated FHIR client. SkinWise then uses that client to retrieve the selected patient's information.

### Authentication flow

`launch.html` → SMART Health IT sandbox → Patient selection and authorization → Redirect to `index.html` → `FHIR.oauth2.ready()` → Authenticated FHIR client → Patient and clinical resource retrieval → SkinWise dashboard.

The application uses read-only scopes for its requested FHIR resources. It does not create, update, or delete patient records.

---

## Requirement 4: Accurate and understandable information

SkinWise distinguishes between information that is not recorded and information that could not be retrieved.

- If a successful FHIR request returns no records, the dashboard displays **"No information recorded."**
- If a FHIR resource request fails, the dashboard displays **"Information unavailable. The health record could not be retrieved."**
- If some resource requests fail, the connection status indicates that some information could not be retrieved.
- If the patient record cannot be loaded, the application displays an error message.
- Missing patient names are displayed as "Name not recorded."
- Missing patient IDs are displayed as "Unavailable."

### Skincare education limitations

Skincare suggestions are based on the concerns selected by the user. They are general educational recommendations and are not generated from a clinical diagnosis.

The application does not diagnose skin conditions, prescribe medication, or replace professional medical advice.

### Data limitations

- The application requests up to 20 resources per clinical category.
- Pagination is not currently implemented.
- The information displayed depends on what is available in the connected sandbox record.
- A missing resource does not establish that the patient does not have the corresponding condition, allergy, or medication.
- The exported FHIR document is an IPS-style summary and has not been independently validated for full International Patient Summary implementation-guide conformance.

---

## Requirement 5: Responsible development

### Synthetic data

SkinWise connects to the SMART Health IT R4 sandbox for development and demonstration. The sandbox provides synthetic patient records.

The application is intended for educational and demonstration purposes and should not be used to process real patient information.

### Security and privacy

- The application does not include a client secret in its public GitHub repository.
- The client ID is a public application identifier, not a password or secret.
- SMART authentication is handled through the FHIR client library.
- The application uses read-only FHIR scopes.
- The health summary is encrypted in the browser before it is uploaded to the sharing service.
- A randomly generated 256-bit key is used for the JWE encryption process.
- The generated SMART Health Link contains the information needed to access and decrypt the shared summary.
- The link must be treated as sensitive because anyone who obtains the complete link may be able to access the shared information.

### Limitations

- The application is read-only and does not modify patient records.
- It uses synthetic sandbox data for testing.
- It relies on an external demonstration sharing service for SMART Health Link creation and storage.
- It does not independently verify the clinical accuracy of the sandbox data.
- Skincare suggestions are educational and are not a substitute for a dermatologist or healthcare professional.
- The generated summary is IPS-style and is not claimed to be fully validated against the official IPS implementation guide.

---

## Requirement 6: "Kill the Clipboard" feature

**Applicable:** SkinWise is patient-facing and includes a health information sharing feature.

### Purpose

Patients may need to share their health information with another healthcare professional or care setting. Re-entering medical information or manually transferring records can be time-consuming and may lead to incomplete information.

SkinWise provides a way to create a shareable summary of the connected patient's FHIR information.

### How it works

1. SkinWise retrieves the selected patient's FHIR information.
2. The application creates a FHIR document Bundle using `ipsBundle()`.
3. The summary includes the Patient resource and available clinical resources.
4. The application encrypts the Bundle using JSON Web Encryption (JWE).
5. The encrypted file is uploaded to the configured SMART Health Link sharing service.
6. SkinWise creates a SMART Health Link payload containing the link information and encryption key.
7. The application displays the resulting share link and generates a QR code.
8. The user can copy the link or share the QR code with an intended recipient.

### Code

- `ipsBundle()` creates the FHIR document Bundle.
- `makeEntry()` creates entries for the included resources.
- `makeSection()` organizes resources into Composition sections.
- `createHealthLink()` encrypts the summary and uploads it to the sharing service.
- `drawQr()` generates the QR code.
- The Copy Share Link button allows the user to copy the generated link.

### Limitations

The recipient must have a compatible SMART Health Link viewer to access the shared summary. The current demonstration uses an external viewer and sharing service. The application does not currently provide a built-in recipient authentication process, passcode, or expiration control.

The sharing workflow is intended for demonstration with synthetic patient records.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | Main application, patient dashboard, FHIR retrieval, skincare suggestions, summary export, and health link generation |
| `launch.html` | Starts the SMART standalone patient authorization process |
| `.nojekyll` | Helps GitHub Pages serve repository files without Jekyll processing |
| `README.md` | Project documentation, launch instructions, and credential requirements |

---

## Publishing your own copy

1. Fork or clone the repository.
2. Keep the required application files, including `launch.html`, `index.html`, and `.nojekyll`.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Choose the `main` branch and the `/(root)` folder.
6. Save the settings.
7. After deployment, open your GitHub Pages URL and test the SMART launch.

---

## References

- SMART App Launch: https://hl7.org/fhir/smart-app-launch/
- FHIR R4: https://hl7.org/fhir/R4/
- International Patient Summary: https://hl7.org/fhir/uv/ips/
- SMART Health Links: https://smarthealth.cards/
- SMART Health IT Sandbox: https://launch.smarthealthit.org/
