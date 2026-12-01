# Cloudability Tools

A collection of scripts, tools, and examples for automating common Cloudability tasks through APIs.

## Overview

The Cloudability solutions in this directory are primarily intended to provide working examples of Cloudability APIs and to support ad-hoc automation and bulk operations.

The current solutions include:

- Account Group Updater
- Business Mapping Updater
- Hierarchical Business Mapping Updater
- Views Updater
- Postman collections for Cloudability API exploration

Each solution is located in its own subdirectory and should be reviewed using the solution's README before use.

## Supported Solutions

### Account Group Updater

**Purpose:** Bulk update Account Group values for cloud accounts based on CSV files

**Location:** `account-group-updater/update_ag_entries.py`

**Capabilities:**

- Updates account group assignments from CSV files
- Automatically creates backups before making changes
- Supports multiple CSV files in one run
- Handles AWS account ID formatting by adding hyphens
- Can delete entries by leaving values blank

**Usage:**

```text
cd cloudability/account-group-updater
python update_ag_entries.py <api_key> [-delay <seconds>]
```

**Parameters:**

- `<api_key>` is required
- `-delay <seconds>` is optional and controls the delay between API calls, with a default of 0.5 seconds

**CSV Requirements:**

The first column should be one of:

- `vendor_account_identifier`
- `account_identifier`
- `Account Number`

Subsequent columns should contain Account Group names that already exist in Cloudability.

The tool automatically creates backup files in a `backups/` folder. Empty values in the CSV delete the corresponding Account Group entry.

Before processing large numbers of accounts, consider using the delay parameter and testing with a small dataset.

### Business Mapping Updater

**Purpose:** Create and update Business Mappings in Cloudability from CSV files

**Location:** `business-mapping-update/update_mappings_from_csv.py`

**Capabilities:**

- Creates new business mappings or updates existing ones
- Groups values into statements automatically
- Supports multiple business mappings per CSV
- Provides test and debug modes
- Provides detailed error reporting for invalid expressions

**Usage:**

```text
cd cloudability/business-mapping-update
python update_mappings_from_csv.py <api_key> [-test] [-debug]
```

**Parameters:**

- `<api_key>` is required
- `-test` uses test mappings instead of CSV files
- `-debug` generates JSON files without updating Cloudability

**CSV Format:**

The first column is the match dimension and the remaining columns are business mapping names.

Supported match dimension formats include:

- `TAG['tag_name']`
- `BUSINESS_DIMENSION['dimension_name']`
- `DIMENSION['dimension_name']`

Business mapping names must exactly match names in Cloudability.

Use `-debug` to preview generated JSON before applying changes.

### Hierarchical Business Mapping Updater

**Purpose:** Create and update Hierarchical Business Mappings in Cloudability

**Location:** `update-hierarchical-bm/update_hbm.py`

**Capabilities:**

- Creates or updates hierarchical business mappings
- Uses the same CSV format as Cloudability's UI import
- Supports multiple hierarchy levels
- Automatically finds the base business mapping

**Usage:**

```text
cd cloudability/update-hierarchical-bm
python update_hbm.py <api_key> [-region <region>] [-name <name>
```

**Parameters:**

- `<api_key>` is required
- `-region <region>` is optional and identifies the Cloudability region
- `-name <name>` is optional and sets the HBM name, otherwise the CSV filename is used

The first CSV column must be the name of an existing business mapping. Subsequent columns define the hierarchy levels.

The tool updates an existing HBM with the same name if one exists.

### Views Updater

**Purpose:** Mass create and update views in Cloudability

**Location:** `views-updater/views_updater.py`

**Capabilities:**

- Creates new views or updates existing ones
- Supports multiple filters per view
- Preserves sharing settings when updating
- Handles supported Cloudability filter comparators
- Can process multiple CSV files

**Usage:**

```text
cd cloudability/views-updater
python views_updater.py <api_key> [-region <region>]
```

**Parameters:**

- `<api_key>` is required
- `-region <region>` is optional

The CSV format includes:

1. View Name
2. Dimension
3. Comparator
4. Value1, Value2, and additional values as needed

Supported comparators in the current solution include:

- `==` equals
- `!=` not equals
- `=@` contains
- `!=@` does not contain

Multiple rows with the same view name add filters to that view.

## Postman Collections

The Cloudability directory includes Postman collections for exploring and working with the Cloudability API.

See the [Postman README](postman-collection/README.md) for current information about the available collections, environments, setup, authentication, and usage.

## Common Prerequisites

Specific prerequisites vary by solution. Review the README in the solution directory before use.

The existing Python solutions require Python 3.x and use the Apptio Tools Library and/or additional Python packages as documented by the solution.

The existing solutions use Cloudability API credentials. Keep credentials out of source code, command history, logs, screenshots, and committed files.

## Testing and Execution Safety

Before running a solution:

- Test with a small dataset when practical
- Review the expected changes
- Use available test or debug modes
- Back up existing configurations when appropriate
- Verify that required Cloudability objects already exist
- Use appropriate permissions

After execution:

- Verify the results in Cloudability
- Review output for errors, warnings, skipped items, and failures
- Retain relevant backups or logs when appropriate

Individual solution READMEs should document solution-specific testing, execution safety, recovery, and known limitations.

## Troubleshooting

### Missing API Key

Ensure the required API credential is supplied using the method documented by the specific solution.

### CSV Not Found

Ensure the CSV file is in the location expected by the solution and that the filename and extension meet the solution requirements.

### Rate Limiting

For tools that provide a delay option, increase the delay and consider processing smaller batches.

### Account or Mapping Not Found

Verify that the referenced Cloudability account, Account Group, business mapping, or other object exists and that its name or identifier matches the value expected by the solution.

### CSV Encoding Issues

Save CSV files as UTF-8. The existing tools use `charset-normalizer` where applicable to detect encoding.

### Business Mapping Expression Errors

Use the Business Mapping Updater debug mode to review generated JSON and verify the match dimension format and values.

## Additional Resources

- [IBM Apptio Tools](https://github.com/IBM/Apptio-Tools)
- [Apptio Tools Library](https://github.com/ibm/apptio-tools-lib)
- Cloudability API documentation
- IBM Apptio product documentation

## Contributing

Cloudability solutions are part of the IBM Apptio Tools repository and follow the repository-wide contribution process.

See the repository [CONTRIBUTING.md](../CONTRIBUTING.md) for contribution requirements.

When adding or substantially changing a Cloudability solution:

- Include or update the solution's README
- Document prerequisites, authentication, dependencies, testing, limitations, maturity, and lifecycle
- Do not include credentials, customer-sensitive information, or unauthorized IBM or third-party material
- Follow the repository DCO and licensing requirements

## Disclaimer

These solutions are provided as-is and may not be officially supported or endorsed by IBM.

IBM GitHub hosting does not by itself imply that a solution is an official IBM offering or that IBM provides direct support for the solution.

Always evaluate and test solutions in your own environment before production use. Review the changes a solution will make, use appropriate permissions, and maintain backups when appropriate.

See each solution's README for solution-specific limitations, maturity, lifecycle, support, and feedback information.
