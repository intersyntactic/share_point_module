# Changelog

## 0.1.0

- First release. `GraphId`, `DriveFolder`, `FolderListing`, `DocumentName`,
  the `list_documents` and `read_document` tools and `bin/listing_rules`,
  moved from is_documents_module with their history, as they are in its
  0.9.0: on is_airlock_api 0.32, is_tool 0.21 and is_flight_rules 0.21, where a redirect
  from Graph's `/content` is followed only under a mission's
  `followRedirect` row. They read Word text through is_documents_module,
  which no longer holds them from its 0.10.0.
