# 07. S3 Read/Write Test from Databricks

## 1. Objective

Verify that Databricks Serverless can read and write data to Amazon S3 through the Unity Catalog External Location.

The test uses the Storage Credential and External Location configured in the previous steps.

## 2. Test Environment

| Item | Value |
|---|---|
| Cloud Provider | AWS |
| AWS Region | ap-northeast-1 (Tokyo) |
| Databricks Workspace | `visidea-databricks-tokyo` |
| Compute | Serverless |
| External Location | `visidea_s3_tokyo` |
| Storage Credential | `databricks-uc-<databricks-id>-visidea_s3_tokyo` |
| Target S3 Prefix | `raw/` |

The actual S3 bucket name and AWS account ID are omitted from this documentation.

## 3. Notebook Preparation

A Databricks Notebook was created in the user's workspace.

| Item | Value |
|---|---|
| Notebook Name | `test_s3_read_write` |
| Location | Workspace / Users / User |
| Compute | Serverless |
| Execution Status | Not executed |

The notebook is intended for testing S3 access.

## 4. Test Configuration

The first cell defines the target S3 path.

```python
# S3 External Location test
external_location = "s3://<actual-bucket-name>/raw/"

print(f"Target path: {external_location}")
```

The actual bucket name is configured in the notebook and is not included in this public documentation.

## 5. Write Test

The following code is prepared to write a small text file to S3.

```python
test_file = external_location + "databricks_s3_test.txt"

dbutils.fs.put(
    test_file,
    "Hello from Databricks Serverless!\n",
    overwrite=True
)

print(f"File written: {test_file}")
```

### Expected Result

A text file named `databricks_s3_test.txt` should be created under the S3 `raw/` prefix.

```text
s3://<actual-bucket-name>/
└── raw/
    └── databricks_s3_test.txt
```

**Execution status: Pending**

## 6. Read Test

After the write test succeeds, read the file back from S3.

```python
content = dbutils.fs.head(test_file)

print(content)
```

### Expected Result

```text
Hello from Databricks Serverless!
```

**Execution status: Pending**

## 7. Validation Checklist

| Task | Status |
|---|---|
| Create test Notebook | Completed |
| Select Serverless Compute | Completed |
| Configure S3 target path | Completed |
| Prepare write test code | Completed |
| Execute write test | Completed |
| Confirm file in S3 Console | Completed |
| Execute read test | Completed |
| Verify returned contents | Completed |

## 8. Cost Considerations

Serverless Compute execution may incur Databricks DBU charges.

Before executing the notebook:

- Confirm the selected workspace and compute.
- Understand the expected DBU charges.
- Keep the test workload small.
- Avoid unnecessary repeated executions.

S3 storage and request charges may also apply, although the cost of this small test is expected to be negligible.

## 9. Results and Next Steps

### Test Results

The end-to-end S3 read/write test was successfully completed.

- Databricks Serverless successfully wrote a text file to Amazon S3.
- The file was confirmed in the AWS S3 Console.
- The file contents were successfully read back from Databricks.
- The file contents were also verified through the S3 Console.

**Result: Successfully validated Databricks Serverless access to Amazon S3 through Unity Catalog External Location.**

### Next Steps

1. Update the AWS vs Azure architecture comparison based on the completed implementation.
2. Review the IAM role configuration and access permissions.
3. Consider additional security and governance improvements.

The current implementation demonstrates a working integration between Databricks Serverless, Unity Catalog, and Amazon S3.
