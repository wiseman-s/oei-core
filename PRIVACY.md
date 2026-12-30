# Privacy

OEI Core processes energy datasets that users supply through its Python library, CLI and REST API.

## Personal data
OEI Core is not designed to require personal data. However, user-supplied datasets may contain it, for example household meter readings, customer identifiers or precise locations. Provenance records and exports may carry it too.

## Storage and transfer
- The command line writes exports to `exports/` by default.
- With `--record`, `oei harmonise` also saves provenance to a local SQLite database (`~/.oei/provenance.db` by default): dataset and source details, field definitions, record count, source hash, processing steps and quality results.
- The REST API returns a quality summary and source hash. It does not write exports or provenance records.
- OEI Core's own code does not send data to external services.
- Files are kept until you delete them. To remove stored data, delete the exported files and the provenance database.

## Responsibilities of operators
Anyone running OEI Core with personal data is responsible for complying with applicable law, including Kenya's Data Protection Act, 2019. Before loading data:

- have a lawful basis for processing it;
- remove, pseudonymise or aggregate identifiers where possible;
- restrict access to the API, stored files and exports.

## Security controls
OEI Core currently has no built-in authentication or encryption. The REST API reads file paths on the server, so do not expose it to a network. Operators must protect the machine, the data files and the database.

## Reporting
Report security issues as described in `SECURITY.md`. Privacy contact: alphageek254@gmail.com
