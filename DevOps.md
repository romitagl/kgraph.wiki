# Docker

- Best practices for writing Dockerfiles: https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

# Terraform

- [Configure Terraform in Azure Cloud Shell with Bash](https://learn.microsoft.com/en-us/azure/developer/terraform/get-started-cloud-shell-bash?tabs=bash)

# Grafana

- [A set of modern Grafana dashboards for Kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes): https://medium.com/@dotdc/a-set-of-modern-grafana-dashboards-for-kubernetes-4b989c72a4b2

# Tools

## Load Testing

- [Grafana k6](https://k6.io/open-source/): A modern load testing tool built for developer happiness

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

- [s3fs](https://github.com/s3fs-fuse/s3fs-fuse): s3fs allows Linux, macOS, and FreeBSD to mount an S3 bucket via FUSE. s3fs preserves the native object format for files, allowing use of other tools like [AWS CLI](https://github.com/aws/aws-cli)

**Note**: Examples using a min.io server, `--endpoint-url` can be removed for standard S3.

- To list your buckets: `aws --endpoint-url https://play.min.io:9000 s3 ls`

- To list contents inside bucket: `aws --endpoint-url https://play.min.io:9000 s3 ls --human-readable --summarize s3://mybucket`

- To make a bucket: `aws --endpoint-url https://play.min.io:9000 s3 mb s3://mybucket`

- To add an object to a bucket: `aws --endpoint-url https://play.min.io:9000 s3 cp simplejson-3.3.0.tar.gz s3://mybucket`

- To delete an object from a bucket: `aws --endpoint-url https://play.min.io:9000 s3 rm s3://mybucket/delete.json` or `aws s3api delete-objects --bucket mybucket --delete file://delete.json`

- To delete recursively a folder from a bucket: `aws --endpoint-url https://play.min.io:9000 s3 rm --recursive s3://mybucket/myfolder`

- To delete multiple objects from a bucket: `aws s3api delete-objects --bucket mybucket --delete '{"Objects":[{"Key":"worksheet.xlsx"},{"Key":"purple.gif"}]}'`

- To remove a bucket: `aws --endpoint-url https://play.min.io:9000 s3 rb s3://mybucket`


# Makefile

## Process multiple files in the current folder

- Process all the input *.py* files in the folder and execute `command ` to produce *.zip* output files: `make run_target`

```bash
SRCS := $(wildcard *.py)
OBJS = $(SRCS:.py=.zip)

./%.zip : ./%.py
	command --input $< --output $@

.PHONY: run_target
run_target:: $(OBJS)
```