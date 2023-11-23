Build Locally
```
PERSONAL_ACCESS_TOKEN="ghp_XXXXXXXXXXXXXXXXXXXX"
GITHUB_ACCOUNT="jeroenvermeulen"
echo "${PERSONAL_ACCESS_TOKEN}" | docker login ghcr.io -u "${GITHUB_ACCOUNT}" --password-stdin
docker buildx build --platform linux/amd64,linux/arm64 . --tag "ghcr.io/${GITHUB_ACCOUNT}/bunnycdn-operator:dev" --push
```