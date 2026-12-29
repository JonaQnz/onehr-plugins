# OnEHR Plugins

Plugin catalogue for [OnEHR](https://github.com/JonaQnz/OnEHR), the visual form builder and clinical runtime for openEHR.

Every plugin is one JSON file in `submissions/` with its complete source code. The files are checked on every push and pull request.

## Plugins

| Plugin | Version | Purpose | Permissions |
| --- | --- | --- | --- |
| **Terminology** | | | |
| `formbuilder-plugin-hapi-terminology` | 1.0.0 | Code search, validation and own code lists on a HAPI FHIR server | `network:request` |
| `formbuilder-plugin-icd10gm` ¹ | 1.0.0 | ICD-10-GM import from BfArM | `network:request` |
| `formbuilder-plugin-kataloge` ¹ | 1.1.0 | Import of OPS, ICF, ICD-O-3, Alpha-ID-SE, ATC and LOINC | `network:request` |
| **Integration** | | | |
| `formbuilder-plugin-kis` | 1.0.0 | Patient data from HL7 v2 ADT messages | `patient:read`, `patient:write` |
| `formbuilder-plugin-outbox` | 1.0.0 | Signed webhooks and e-mail notifications with retries | `network:request` |
| `formbuilder-plugin-sso` | 1.0.0 | Single sign-on through OpenID Connect | `network:request` |
| **Documentation** | | | |
| `formbuilder-plugin-pdf` | 1.0.0 | Forms and doctor's letters as PDF | `patient:read` |
| `formbuilder-plugin-koerperschema` | 1.0.0 | Body chart for pain, wounds and other findings | none |
| `formbuilder-plugin-ki` | 1.0.0 | Suggests form values from free text for confirmation by a person | `network:request`, `patient:read` |
| `formbuilder-plugin-patientenlink` | 1.0.0 | Lets patients fill in a form through an expiring link | none |
| **Data and form design** | | | |
| `formbuilder-plugin-auswertung` | 1.0.0 | Pseudonymised overview, XLSX and CSV export of submitted forms | `records:read` |
| `formbuilder-plugin-iframe` ² | 1.1.0 | Form field that embeds a web page | `form:read` |
| `formbuilder-plugin-postal-lookup` | 1.1.0 | City and state for postal codes in DE, AT, CH and LI | `network:request` |

¹ Requires `formbuilder-plugin-hapi-terminology`.
² Brings its own web module and therefore has to be part of the OnEHR image.

`formbuilder-plugin-clinical-scores` is built into OnEHR and not listed here.

## Installation

The plugins above are included in OnEHR and only need to be switched on under **Administration → Plugins**. To review or install a version from this catalogue:

1. Download the file from `submissions/`.
2. In OnEHR, open **Administration → Plugins → Einreichungen** and select it under *Vorbereitete Datei*.
3. Read the source code and dependencies, then approve the submission.
4. Install the plugin from the local catalogue.

The [plugin guide](https://github.com/JonaQnz/OnEHR/blob/develop/docs/plugin-store.md) describes the process, its limits and the installation with the image.

## Security

A plugin runs as server code with access to everything OnEHR can reach, including patient data. The listed permissions are statements of the plugin and not a technical barrier. The automated check covers structure, names, dependencies and simple patterns for credentials. It does not run the code and cannot detect malicious behaviour. Install only what you have reviewed.

## Contributing

1. In OnEHR, open the details of your plugin and choose **Für den Hub vorbereiten**.
2. Add the downloaded file to `submissions/`, one file per version.
3. Run `node build.mjs` with Node.js 22 and open a pull request.

Submissions must not contain credentials or patient data. They are visible as soon as the pull request is opened.

## License

The plugins are licensed under the [MIT License](LICENSE), like OnEHR itself. Code systems such as ICD-10-GM, OPS, ATC or LOINC are not included; the plugins load them from their publishers, whose terms apply.
