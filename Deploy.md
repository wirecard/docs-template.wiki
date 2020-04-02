# Deploy

For Github Pages, use any of the available Github Actions on the [marketplace](https://github.com/marketplace?type=actions&query=github+pages).

For AWS S3, use any of the available Github Actions on the [marketplace](https://github.com/marketplace?type=actions&query=s3)
or use our own deployment workflow for S3 [wirecard/s3-deploy](https://github.com/wirecard/s3-deploy/).

For other platforms, simply search the marketplace for a solution.

## Wirecard/S3

We recomment you use our own deployment workflow for S3 [wirecard/s3-deploy](https://github.com/wirecard/s3-deploy/).

### Secrets
For the deployment to S3, some environment variables must be supplied:
* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`
* `AWS_REGION`
* `AWS_S3_BUCKET`
