# Credential references

A credential reference points to an item held in an external credential system. TekDocs does not store or retrieve the credential value.

## Add a reference

Open **Operations → Credential links** in the owning workspace. Search remains
visible, and selecting a saved title opens its record. **New credential link** is
the collection's primary action for authorized users; opening the external item
remains the record's primary action.

The current supported adapter uses a 1Password Private Link to the original vault item; public sharing links and arbitrary URLs are rejected. Use the supported provider link and descriptive metadata to identify the external item. Keep the reference in the workspace that owns the related system. Verify the destination through the credential provider using your own authorized account.

Never paste passwords, tokens, recovery codes, private keys or secret notes into the reference, document body or attachment. Access to a TekDocs reference does not grant access to the external vault, and a visible link does not prove the destination still exists.

If a link becomes invalid, update its metadata through the normal authorized workflow. Handle rotation and revocation in the authoritative credential system.

See [Account security](Account-security) and [Product boundaries](Product-boundaries).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
