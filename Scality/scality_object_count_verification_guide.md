# Scality -- Object Count & Storage Size Verification Guide

**Purpose:** Reusable steps to check object counts and logical storage
size in Scality DEV, SIT, and UAT.

**Tool:** AWS CLI 2.x\
**Terminal:** Git Bash on Windows\
**Storage:** Scality RING (S3-compatible API)

------------------------------------------------------------------------

## 1. Prerequisites

Check that AWS CLI is installed:

``` bash
aws --version
```

You also need each environment's S3 endpoint, access key, secret key,
and bucket name.

## 2. Configure AWS CLI profiles

Use separate profiles so one environment's credentials do not overwrite
another's.

### DEV (default profile)

``` bash
aws configure
```

Enter the DEV access key, secret key, region (for example `us-east-1`),
and output format (`json`).

### SIT

``` bash
aws configure --profile sit
```

Enter the SIT credentials, region, and output format.

### UAT

``` bash
aws configure --profile uat
```

Enter the UAT credentials, region, and output format.

**Important:** `aws configure` without `--profile` updates the `default`
profile. Named profiles are configured separately. Git Bash windows
share the same AWS configuration files; opening another window does not
create separate credentials.

If you left the region or output format blank, set them explicitly. For
UAT:

``` bash
aws configure set region us-east-1 --profile uat
aws configure set output json --profile uat
```

Change `uat` to the relevant profile as needed.

## 3. Verify profiles

``` bash
aws configure list
aws configure list --profile sit
aws configure list --profile uat
```

  Environment   AWS CLI profile
  ------------- -----------------
  DEV           `default`
  SIT           `sit`
  UAT           `uat`

For DEV, `profile: <not set>` is normal when using the default profile.
Access keys and secret keys should appear masked. Never share actual
credentials.

## 4. Test Scality connectivity

### DEV

``` bash
aws s3api list-buckets --endpoint-url "http://DEV_ENDPOINT" --no-cli-pager
```

### SIT

``` bash
aws s3api list-buckets --profile sit --endpoint-url "http://SIT_ENDPOINT" --no-cli-pager
```

### UAT

``` bash
aws s3api list-buckets --profile uat --endpoint-url "http://UAT_ENDPOINT" --no-cli-pager
```

Replace each placeholder with the actual S3 endpoint. Use `https://` if
required by the environment. A successful response returns the buckets
visible to your credentials.

## 5. Check object count and total size

This is the main command:

``` bash
aws s3 ls s3://BUCKET_NAME --recursive --summarize --endpoint-url "http://S3_ENDPOINT" --no-cli-pager
```

For SIT and UAT, add the relevant profile.

  Option               Purpose
  -------------------- ------------------------------------------
  `aws s3 ls`          Lists objects in a bucket
  `s3://BUCKET_NAME`   Identifies the bucket
  `--recursive`        Includes objects under all prefixes
  `--summarize`        Prints total object count and total size
  `--profile`          Selects a named AWS CLI profile
  `--endpoint-url`     Specifies the Scality S3 endpoint
  `--no-cli-pager`     Prevents output from opening in a pager

### DEV example

``` bash
aws s3 ls s3://teamsync-documents --recursive --summarize --endpoint-url "http://DEV_ENDPOINT" --no-cli-pager
```

### SIT example

``` bash
aws s3 ls s3://bkt-dms-sit --recursive --summarize --profile sit --endpoint-url "http://SIT_ENDPOINT" --no-cli-pager
```

### UAT example

``` bash
aws s3 ls s3://bkt-dms-uat --recursive --summarize --profile uat --endpoint-url "http://UAT_ENDPOINT" --no-cli-pager
```

Replace endpoint placeholders with actual URLs. Keep the bucket name
separate from the endpoint URL.

### Example output

``` text
Total Objects: 22441
Total Size: 3430703962
```

-   **Total Objects:** number of current objects returned by the
    listing.
-   **Total Size:** combined logical object size, in bytes.

The CLI enumerates objects through S3 listing requests. It may take time
on large buckets because it must retrieve all pages before printing the
summary.

## 6. Convert bytes to GB or GiB

`Total Size` is reported in **bytes**.

``` text
KB  = Bytes / 1024
MB  = Bytes / 1024 / 1024
GiB = Bytes / 1024 / 1024 / 1024
GB  = Bytes / 1,000,000,000
```

Example:

``` text
Total Size = 3430703962 bytes

GB  = 3430703962 / 1,000,000,000 = 3.43 GB
GiB = 3430703962 / 1024 / 1024 / 1024 = 3.19 GiB
```

Use GB (decimal) or GiB (binary) consistently in reports. Do not label a
GiB value as GB.

## 7. Common errors and troubleshooting

### `SignatureDoesNotMatch`

Possible causes:

-   Incorrect access key or secret key.
-   Credentials for the wrong environment.
-   Incorrect endpoint.
-   Incorrect signing region.
-   Client/server clock difference.

Check the profile:

``` bash
aws configure list --profile sit
```

Verify the credentials, endpoint, and signing-region requirements with
the Scality administrator. A profile being configured does not prove
that Scality accepts it; the `list-buckets` test confirms authentication
and connectivity.

### `The config profile (sit) could not be found`

Create it:

``` bash
aws configure --profile sit
```

### `Could not connect to the endpoint URL`

Check that the endpoint hostname and port are correct, VPN/network
access is available, and the scheme (`http` or `https`) is correct.

Correct structure:

``` bash
--endpoint-url "http://YOUR_S3_ENDPOINT"
```

Do not append the bucket name or CLI options to the endpoint URL. Do not
accidentally include `--no-cli-pager` inside the URL.

### Git Bash shows `>` and waits

It may be waiting for the rest of an incomplete multiline command. Press
`Ctrl+C`, then retry the command on one line.

## 8. Important considerations for large buckets

-   S3 listing typically returns up to 1,000 objects per response; the
    CLI requests additional pages as needed.
-   Recursive listing enumerates the objects, so very large buckets can
    take a long time and generate many requests.
-   For billions of objects, investigate Scality management statistics
    or supported monitoring metrics instead of repeatedly enumerating
    every object.
-   The reported size is logical object size, not necessarily physical
    disk consumption. Replication, erasure coding, metadata, and storage
    overhead affect physical capacity.
-   In a versioned bucket, this listing counts current listed objects;
    it does not count all historical versions or delete markers.
-   The result reflects only objects the configured credentials are
    permitted to list.

## 9. Environment reporting template

Record results for every bucket and sum the bucket totals:

  -------------------------------------------------------------------------
  Environment     Bucket count  Total objects     Total size     Total size
                                                     (bytes)           (GB)
  ------------- -------------- -------------- -------------- --------------
  DEV                      ---            ---            ---            ---

  SIT                      ---            ---            ---            ---

  UAT                      ---            ---            ---            ---

  **Overall**          **---**        **---**        **---**        **---**
  -------------------------------------------------------------------------

If a bucket has not been checked, mark it as **Not checked** rather than
assuming it is empty.

## 10. Quick reference

  Task                    Command
  ----------------------- ------------------------------------
  Check AWS CLI version   `aws --version`
  Configure DEV           `aws configure`
  Configure SIT           `aws configure --profile sit`
  Configure UAT           `aws configure --profile uat`
  Verify DEV              `aws configure list`
  Verify SIT              `aws configure list --profile sit`
  Verify UAT              `aws configure list --profile uat`

### Object-count command templates

**DEV**

``` bash
aws s3 ls s3://BUCKET_NAME --recursive --summarize --endpoint-url "http://DEV_ENDPOINT" --no-cli-pager
```

**SIT**

``` bash
aws s3 ls s3://BUCKET_NAME --recursive --summarize --profile sit --endpoint-url "http://SIT_ENDPOINT" --no-cli-pager
```

**UAT**

``` bash
aws s3 ls s3://BUCKET_NAME --recursive --summarize --profile uat --endpoint-url "http://UAT_ENDPOINT" --no-cli-pager
```

------------------------------------------------------------------------

**Main takeaway:** To check the current object count and total logical
size of a Scality bucket, use `aws s3 ls` with `--recursive` and
`--summarize`, the correct profile, and the correct environment
endpoint.
