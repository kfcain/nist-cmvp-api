# NIST CMVP API Reference

Static JSON API for NIST Cryptographic Module Validation Program data.

- **764** active validated modules
- **4,822** historical modules
- **176** modules in process
- **5,586** certificate detail records
- **1,968** certificates with algorithm summaries
- No auth required, unofficial project, GitHub Pages hosted.

Base URL: `https://kfcain.github.io/nist-cmvp-api/`

## Endpoints

### Index
`GET api/index.json` — API discovery endpoint with resource paths, documentation links, feature flags, and current counts.

### Metadata
`GET api/metadata.json` — Generation timestamp, source URLs, dataset counts, extraction metrics, and algorithm extraction status.

### JSON Schemas
`GET api/schemas/index.schema.json` — JSON Schema discovery document for the static API response files.

### Certificate Index
`GET api/certificates/index.json` — Compact discovery index for all 5,586 per-certificate detail files, including certificate numbers, datasets, paths, vendor/module names, statuses, standards, and algorithm counts.

### Search Indexes
`GET api/indexes/vendors.json`, `GET api/indexes/algorithms.json`, `GET api/indexes/statuses.json`, and `GET api/indexes/standards.json` — Split lookup files for common client-side search by vendor, algorithm, status, and standard.

### Data Quality
`GET api/data-quality.json` — Latest run quality report with misses, refreshed records, fallback usage, changed certificates, cache reuse checks, and the next scheduled weekly run.

### Changes
`GET api/changes.json` — Cumulative newest-first feed of added, removed, and summary-changed certificate numbers across recent weekly runs.

### Consumer Examples
`GET api/examples.json` — Copy-ready curl, Python, JavaScript, and agent-oriented query examples for vendor, module, algorithm, status, and standard lookups.

### Active Modules
`GET api/modules.json` — All 764 active validated modules.

Example response (truncated):

```json
{
  "metadata": {
    "generated_at": "2026-12-06T09:44:22.339864Z",
    "total_modules": 764
  },
  "modules": [
    {
      "Certificate Number": "5605",
      "Vendor Name": "Google, LLC",
      "Module Name": "Look-aside Cryptography and Compression Engine (LCE)",
      "Module Type": "Hardware",
      "Validation Date": "11/26/2026",
      "standard": "FIPS 140-3",
      "status": "Active",
      "overall_level": 1,
      "sunset_date": "11/25/2031",
      "algorithms": [
        "AES",
        "ECDSA",
        "EDDSA",
        "HMAC",
        "RSA",
        "SHA"
      ],
      "security_policy_url": "https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5605.pdf",
      "certificate_detail_url": "https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5605",
      "detail_available": true,
      "algorithm_extraction": {
        "schema_version": "1.0",
        "status": "cached",
        "configured_source": "crawl4ai",
        "source": "crawl4ai",
        "source_url": "https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5605.pdf",
        "cached": true,
        "fallback_used": false,
        "cache_version": "2026-04-15-legacy-v1",
        "algorithm_count": 6,
        "detailed_algorithm_count": 27
      },
      "description": "The Look-aside Cryptography and Compression Engine (LCE) module is comprised of a sub-chip cryptographic subsystem in the Google IN762 SoC. The module provid...",
      "caveat": "When operated in approved mode with module Integrated Compute Complex (ICC) validated to FIPS 140-3 under Cert. #5550 operating in approved mode. No assuranc..."
    }
  ]
}
```

Each active module includes certificate identifiers, vendor/module names, validation metadata, direct Security Policy links, NIST detail URLs, detail availability flags, and algorithm extraction provenance when algorithms were evaluated.

### Historical Modules
`GET api/historical-modules.json` — All 4,822 expired or revoked modules for historical lookups.

### Modules In Process
`GET api/modules-in-process.json` — All 176 modules currently in the validation pipeline.

### Algorithms
`GET api/algorithms.json` — Algorithm usage summary across 1,968 certificates in the current build.

`algorithm_extraction` records the configured source, actual source, cache/fallback status, source URL, and extracted row counts for each evaluated certificate.

Example response (truncated):

```json
{
  "total_unique_algorithms": 19,
  "total_certificate_algorithm_pairs": 17818,
  "algorithms": {
    "AES": {
      "count": 1826,
      "certificates": [
        5605,
        5577,
        5598,
        5576,
        5597
      ]
    }
  }
}
```

### Certificate Details
`GET api/certificates/{certificate}.json` — Structured detail record for a specific certificate, including vendor/contact data, related files, validation history, and extracted algorithms when available.

Example response (truncated):

```json
{
  "metadata": {
    "generated_at": "2026-12-06T09:44:22.339864Z",
    "dataset": "active",
    "source": "https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5605"
  },
  "certificate": {
    "certificate_number": "5605",
    "dataset": "active",
    "vendor_name": "Google, LLC",
    "module_name": "Look-aside Cryptography and Compression Engine (LCE)",
    "standard": "FIPS 140-3",
    "status": "Active",
    "module_type": "Hardware",
    "overall_level": 1,
    "validation_dates": [
      "11/26/2026"
    ],
    "sunset_date": "11/25/2031",
    "caveat": "When operated in approved mode with module Integrated Compute Complex (ICC) validated to FIPS 140-3 under Cert. #5550 operating in approved mode. No assuranc...",
    "security_level_exceptions": [
      "Non-invasive security: N/A",
      "Mitigation of other attacks: N/A"
    ],
    "vendor": {
      "name": "Google, LLC",
      "website_url": "http://www.google.com",
      "contact_email": "FIPS-crypto-officer@google.com"
    },
    "related_files": [
      {
        "label": "Security Policy",
        "url": "https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5605.pdf"
      }
    ],
    "validation_history": [
      {
        "date": "11/26/2026",
        "type": "Initial",
        "lab": "Acumen Security"
      }
    ],
    "algorithms": [
      "AES",
      "ECDSA",
      "EDDSA",
      "HMAC",
      "RSA"
    ],
    "algorithm_extraction": {
      "schema_version": "1.0",
      "status": "cached",
      "configured_source": "crawl4ai",
      "source": "crawl4ai",
      "source_url": "https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5605.pdf",
      "cached": true,
      "fallback_used": false,
      "cache_version": "2026-04-15-legacy-v1",
      "algorithm_count": 6,
      "detailed_algorithm_count": 27
    }
  }
}
```

Current build contains 5,586 certificate detail records across active and historical datasets.

## Workflows

### Discover the API surface
```
GET api/index.json → endpoints, docs links, feature flags, counts
GET api/metadata.json → freshness, scrape provenance, and extraction metrics
GET api/data-quality.json → latest run misses, refreshes, fallbacks, changed certs, and next scheduled run
GET api/changes.json → recent added, removed, and summary-changed certificate numbers
```

### Find a module and pull the full certificate record
```
GET api/certificates/index.json → discover every certificate detail path and summary row
GET api/modules.json → locate the certificate number or vendor/module pair
GET api/certificates/5605.json → full detail record for that certificate
```

### Check validation status and history for a certificate
```
GET api/certificates/5605.json → status, sunset_date, validation_history, related_files
```

### Explore algorithm coverage
```
GET api/algorithms.json → counts and certificate lists per algorithm
GET api/indexes/algorithms.json → compact certificate refs keyed by algorithm
GET api/modules.json → filter module rows by algorithms[] entries and inspect algorithm_extraction
```

## Caveats

- **Unofficial:** This project mirrors public CMVP data and is not affiliated with NIST. Use `https://csrc.nist.gov/projects/cryptographic-module-validation-program` for authoritative source material.
- **Static JSON:** There is no server-side filtering. Use the split search indexes or download the relevant JSON file and filter client-side.
- **CORS:** GitHub Pages does not send permissive CORS headers. Browser JavaScript on another origin will usually need a proxy.
- **404s:** Invalid certificate numbers or file paths return GitHub Pages' default 404 page at `https://kfcain.github.io/nist-cmvp-api`.
- **Algorithms coverage:** `api/algorithms.json` summarizes 1,968 certificates that had algorithm data in this build. `api/metadata.json` reports extraction cache hits, refreshes, failures, misses, and fallback counts.