# Custom fields

Custom fields capture structured information that does not fit the standard record fields. Their definitions and visibility are governed by the application's permissions and workspace boundaries.

Open **Manage**, then **Data model**. **Fields** defines additional values on
organizations, people, sites, and locations. **Categories and tags** defines the
controlled term lists used to organize documents and other supported records. The
older word “taxonomy” still appears in API and route names, but the interface uses
the task the feature performs. Use the **Data model view** selector to move between
these system-wide definitions. An organization workspace shows Fields directly
because category definitions are managed at the MSP level.

## Use custom fields

Review the available definition and expected value before entering data. Keep names and types consistent so other technicians can search and interpret the values. Use an authorized administration workflow to change a definition; do not create near-duplicate fields to work around an access restriction.

Do not store passwords, tokens or other secrets in custom fields. A hidden field is not an external credential vault. Related document keys and exports must still respect the reader's permission to the underlying information.

See [Roles and permissions](Roles-and-permissions), [Credential references](Credential-references) and [Documentation](Documentation).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
