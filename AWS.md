# AWS

## CLI

### Configuration

To configure AWS CLI, type `aws configure`.

```bash
# example
AWS Access Key ID [None]: your-key-id
AWS Secret Access Key [None]: your-secret-access-key
Default region name [None]: your-region
Default output format [None]: ENTER
```

Alternatively, export the environment variables:

```bash
export AWS_ACCESS_KEY_ID='your-key-id'
export AWS_SECRET_ACCESS_KEY='your-secret-access-key'
```

### S3

**Note**: Examples using a min.io server, `--endpoint-url` can be removed for standard S3.

- To list your buckets: `aws --endpoint-url https://play.min.io:9000 s3 ls`

- To list contents inside bucket: `aws --endpoint-url https://play.min.io:9000 s3 ls s3://mybucket`

- To make a bucket: `aws --endpoint-url https://play.min.io:9000 s3 mb s3://mybucket`

- To add an object to a bucket: `aws --endpoint-url https://play.min.io:9000 s3 cp simplejson-3.3.0.tar.gz s3://mybucket`

- To delete an object from a bucket: `aws --endpoint-url https://play.min.io:9000 s3 rm s3://mybucket/argparse-1.2.1.tar.gz`

- To remove a bucket: `aws --endpoint-url https://play.min.io:9000 s3 rb s3://mybucket`

