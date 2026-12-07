
# Deploy an OpenShift Cluster on AWS with STS Using Red Hat ACM

This procedure deploys an OpenShift cluster on AWS from Red Hat ACM using AWS Security Token Service (STS). With STS, in-cluster components use short-lived tokens tied to IAM roles instead of long-lived AWS access keys.

Overview:

1. Create the IAM roles and manifests with `ccoctl`, either with a new OIDC provider (`create-all`) or with an existing one (`create-iam-roles`).
2. Turn the `ccoctl` output into two secrets for the ACM hub.
3. Add the STS settings and secrets to the cluster YAML in the ACM wizard, then create the cluster.

## Prerequisites

- A Linux host (or container) to run `ccoctl`. `ccoctl` is only shipped as a Linux binary.
- `oc` and `openshift-install` for the **same OpenShift version** you will select in the ACM wizard.
- A pull secret (`pull-secret.json`) to extract content from the release image.
- AWS credentials for `ccoctl` with permissions to create IAM roles. Option A also needs permissions to create an IAM OIDC provider, S3 buckets and CloudFront distributions (`--create-private-s3-bucket` uses CloudFront).
- An AWS credential configured in ACM. The installer still uses it to create the cluster infrastructure; STS only applies to cluster components after installation.

## Variables

Set these once and use them in every step. They must match the values entered in the ACM wizard:

```bash
CLUSTER_NAME=ocp1      # Must be exactly the cluster name entered in ACM (also the hub namespace)
CCO_NAME=ocp1          # Prefix for the IAM roles, OIDC provider and S3 bucket created by ccoctl
AWS_REGION=us-east-2   # Must match the region selected in ACM
```

## 1. Provision Cloud Credentials Manifests

Run this step once per cluster.

> **Warning:** It is possible to reuse the same OIDC provider and IAM roles for several clusters, but this is not recommended. Clusters that share the signing key trust each other's service account tokens: a service account in one cluster can assume the IAM roles of the others, because the role trust policy only checks the namespace and service account name. If you reuse the output anyway, you still need to create the secrets from step 2 in each cluster's namespace.

1.1. Download `openshift-install` and `oc` for the target OpenShift version, then extract `ccoctl` from the same release image:

```bash
RELEASE_IMAGE=$(./openshift-install version | awk '/release image/ {print $3}')
oc adm release extract --command=ccoctl --from=$RELEASE_IMAGE -a pull-secret.json --to=.
chmod +x ccoctl
```

1.2. Prepare an `install-config.yaml`. It is only used to filter which credential requests apply, and nothing is created from it. It must use platform `aws`, the same region (`${AWS_REGION}`) and the same capabilities as the cluster you will create in ACM.

1.3. Extract the credential requests:

```bash
mkdir creds-reqs
oc adm release extract \
  --from=$RELEASE_IMAGE \
  -a pull-secret.json \
  --credentials-requests \
  --included \
  --install-config=./install-config.yaml \
  --to=./creds-reqs
```

1.4. Run `ccoctl` with **one** of the following options.

### Option A: Create a New OIDC Provider and IAM Roles (`create-all`)

`ccoctl` creates the signing key pair, the S3 bucket (served through CloudFront), the IAM OIDC provider and the IAM roles, and writes all manifests:

```bash
mkdir cco-output
./ccoctl aws create-all \
  --name=${CCO_NAME} \
  --region=${AWS_REGION} \
  --credentials-requests-dir=./creds-reqs \
  --output-dir=./cco-output \
  --create-private-s3-bucket
```

### Option B: Reuse an Existing OIDC Provider (`create-iam-roles`)

`ccoctl` creates only the IAM roles, trusted by an OIDC provider that already exists in the AWS account. You need:

- The ARN of the existing IAM OIDC provider.
- The **private** signing key whose public key is published by that OIDC provider (for example, `tls/bound-service-account-signing-key.key` from the `ccoctl` output that created it). The new cluster signs its service account tokens with this key, so it must match. AWS only stores the public key (in the bucket's `keys.json`), so the private key can't be recovered from AWS. It can, however, be extracted from any running cluster that uses it (see below).

If you no longer have the private signing key, extract it from a cluster that uses the same OIDC provider. Log in to that cluster as cluster-admin:

```bash
oc get secret bound-service-account-signing-key \
  -n openshift-kube-apiserver \
  -o jsonpath='{.data.service-account\.key}' | base64 -d > bound-service-account-signing-key.key
```

Confirm that the key is one the OIDC provider publishes. The `kid` of a token issued by the cluster must appear in the issuer's `keys.json`:

```bash
# kid of a token the existing cluster issues now
oc create token default -n default | cut -d. -f1 | base64 -d 2>/dev/null; echo

# kids published by the OIDC provider
ISSUER=$(oc get authentication cluster -o jsonpath='{.spec.serviceAccountIssuer}')
curl -s ${ISSUER}/keys.json | jq -r '.keys[].kid'
```

If the `kid` is not in the list, do not use the key: the new cluster would install, but every STS call would fail with `InvalidIdentityToken`.

To find the OIDC provider ARN, use one of these methods.

**From the AWS account.** List the OIDC providers with their issuer URLs:

```bash
for ARN in $(aws iam list-open-id-connect-providers --query 'OpenIDConnectProviderList[].Arn' --output text); do
  echo "$ARN -> $(aws iam get-open-id-connect-provider --open-id-connect-provider-arn $ARN --query Url --output text)"
done
```

If `ccoctl create-all` created the provider, its URL is a CloudFront domain (`xxxx.cloudfront.net`) when `--create-private-s3-bucket` was used. Otherwise it is `<name>-oidc.s3.<region>.amazonaws.com`.

**From a cluster that already uses the OIDC provider.** Log in to that cluster and build the ARN from its issuer:

```bash
ISSUER=$(oc get authentication cluster -o jsonpath='{.spec.serviceAccountIssuer}' | sed 's|^https://||')
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo arn:aws:iam::${ACCOUNT_ID}:oidc-provider/${ISSUER}
```

Confirm that the provider exists:

```bash
aws iam get-open-id-connect-provider --open-id-connect-provider-arn <oidc-provider-arn>
```

> **Warning:** All clusters that use the same OIDC provider and signing key trust each other's service account tokens (see the warning at the top of this step).

```bash
CLUSTER_NAME=ocp2
CCO_NAME=ocp2
AWS_REGION=us-east-2
OIDC_PROVIDER_ARN=arn:aws:iam::<account-id>:oidc-provider/<issuer-host>/<path>  # Existing OIDC provider
SIGNING_KEY=/path/to/bound-service-account-signing-key.key                      # Its private signing key

mkdir -p cco-output/tls
./ccoctl aws create-iam-roles \
  --name=${CCO_NAME} \
  --region=${AWS_REGION} \
  --credentials-requests-dir=./creds-reqs \
  --identity-provider-arn=${OIDC_PROVIDER_ARN} \
  --output-dir=./cco-output

# Copy the signing key where step 2 expects it
cp ${SIGNING_KEY} cco-output/tls/bound-service-account-signing-key.key
```

`create-iam-roles` does not write the `Authentication` manifest (`create-all` does). Create it with the issuer URL of the existing OIDC provider:

```bash
ISSUER_URL=https://$(aws iam get-open-id-connect-provider \
  --open-id-connect-provider-arn ${OIDC_PROVIDER_ARN} \
  --query Url --output text)

cat > cco-output/manifests/cluster-authentication-02-config.yaml <<EOF
apiVersion: config.openshift.io/v1
kind: Authentication
metadata:
  name: cluster
spec:
  serviceAccountIssuer: ${ISSUER_URL}
EOF
```

## 2. Generate the Secrets for RH ACM

2.1. Create the secret YAMLs from the `ccoctl` output:

```bash
cd cco-output

# Signing key secret
oc create secret generic ${CLUSTER_NAME}-bound-sa-key \
  -n ${CLUSTER_NAME} \
  --from-file=bound-service-account-signing-key.key=tls/bound-service-account-signing-key.key \
  --dry-run=client -o yaml > bound-sa-key.yaml

# STS manifests secret (one key per file)
oc create secret generic ${CLUSTER_NAME}-sts-manifests \
  -n ${CLUSTER_NAME} \
  --from-file=manifests/ \
  --dry-run=client -o yaml > sts-manifests.yaml
```

2.2. Print both secrets and copy the output. You will paste it in the ACM wizard in step 3.5:

```bash
cat bound-sa-key.yaml; echo '---'; cat sts-manifests.yaml
```

> **Security:** `tls/bound-service-account-signing-key.key` and `bound-sa-key.yaml` contain the cluster's private service account signing key. Store them securely, or delete them once the cluster is deployed.

## 3. Deploy the Cluster from the RH ACM Web Console

3.1. In RH ACM, fill out the cluster creation form, but do **not** click **Create**. Stop at the last step (**Review and create**) and turn on the YAML view.

![Review and create step with the YAML view open](imgs/img1.png)

3.2. Select the `install-config` tab and add the following as a top-level field (no indentation):

```YAML
credentialsMode: Manual
```

Example:

![credentialsMode: Manual added to install-config](imgs/img2.png)

3.3. Select the `cluster` tab and add the following under `spec`. Replace `<cluster-name>` with the value of `${CLUSTER_NAME}`:

```YAML
  boundServiceAccountSigningKeySecretRef:
    name: <cluster-name>-bound-sa-key
```

Example:

![boundServiceAccountSigningKeySecretRef added under spec](imgs/img3.png)

3.4. In the same `cluster` tab, add the following lines inside the existing `spec.provisioning` block:

```YAML
    manifestsSecretRef:
      name: <cluster-name>-sts-manifests
```

Example:

![manifestsSecretRef added under spec.provisioning](imgs/img4.png)

3.5. Go to the end of the `cluster` tab, add a line with `---`, and paste the output you copied in step 2.2.

Example:

![Secrets pasted at the end of the cluster YAML](imgs/img5.png)

3.6. Click **Create**.

## 4. Verify

The cluster should provision successfully:

![Cluster provisioned successfully](imgs/img6.png)

The cluster should be using STS:

![Cluster details showing STS](imgs/img7.png)

You can also check from the CLI, logged in to the new cluster:

```bash
oc get cloudcredential cluster -o jsonpath='{.spec.credentialsMode}{"\n"}'     # Expected: Manual
oc get authentication cluster -o jsonpath='{.spec.serviceAccountIssuer}{"\n"}' # Expected: the ccoctl OIDC URL
```

### Test STS

The checks above only confirm the configuration. To confirm that AWS accepts the cluster's tokens, run these checks while logged in to the new cluster.

**Components that call AWS are healthy.** If STS is broken, these usually fail first: the ingress operator can't create its load balancer, and the image registry can't create its S3 bucket.

```bash
oc get co ingress image-registry machine-api storage   # Expected: all Available, none Degraded
oc get machines -n openshift-machine-api               # Expected: Running
oc logs -n openshift-machine-api deploy/machine-api-controllers --all-containers --since=1h \
  | grep -iE 'InvalidIdentityToken|AccessDenied|WebIdentityErr'                 # Expected: no output
```

**Credentials secrets use IAM roles.** They must contain `role_arn` and `web_identity_token_file`, not access keys:

```bash
oc get secret aws-cloud-credentials -n openshift-machine-api \
  -o jsonpath='{.data.credentials}' | base64 -d
```

**Assume a role end to end.** This sends AWS the same request an operator sends. `AssumeRoleWithWebIdentity` needs no AWS credentials, so `curl` is enough:

```bash
ROLE_ARN=$(oc get secret aws-cloud-credentials -n openshift-machine-api \
  -o jsonpath='{.data.credentials}' | base64 -d | awk -F' = ' '/role_arn/ {print $2}')
TOKEN=$(oc create token machine-api-controllers -n openshift-machine-api --audience=openshift --duration=10m)

curl -s https://sts.${AWS_REGION}.amazonaws.com/ \
  --data-urlencode Action=AssumeRoleWithWebIdentity \
  --data-urlencode Version=2011-06-15 \
  --data-urlencode RoleArn=${ROLE_ARN} \
  --data-urlencode RoleSessionName=sts-test \
  --data-urlencode WebIdentityToken=${TOKEN} \
  | grep -oE '<(Arn|Expiration|Code|Message)>[^<]*'
```

If STS works, the output shows the assumed role:

```
<Arn>arn:aws:sts::<account-id>:assumed-role/<cco-name>-openshift-machine-api-aws-cloud-credentials/sts-test
<Expiration>...
```

The response also contains temporary AWS credentials, valid for one hour. The `grep` keeps them out of the output.

As a negative test, repeat the `curl` with a token from another service account, for example `oc create token default -n default --audience=openshift`. It must fail with `AccessDenied`, which shows that the role only trusts its own service account.

If assuming the role fails, the error points to the cause:

| Error | Likely cause |
|---|---|
| `InvalidIdentityToken` | The signing key is not in the issuer's `keys.json`, or the issuer URL does not match the OIDC provider |
| `AccessDenied` | The service account does not match the role's trust policy, or the role belongs to another cluster |
| Audience error | The token audience is not `openshift`, the client ID registered on the OIDC provider |

## 5. Clean Up After Destroying the Cluster

Destroying the cluster from ACM does **not** remove the AWS resources created by `ccoctl`. After the cluster is destroyed, remove them.

**Option A** (`create-all`): delete the IAM roles, OIDC provider and S3 bucket:

```bash
ccoctl aws delete --name=${CCO_NAME} --region=${AWS_REGION}
```

**Option B** (`create-iam-roles`): delete **only** the IAM roles. Do not run `ccoctl aws delete`, because it also tries to delete the OIDC provider and S3 bucket that other clusters may still use:

```bash
for ROLE in $(aws iam list-roles --query "Roles[?starts_with(RoleName, '${CCO_NAME}-')].RoleName" --output text); do
  for POLICY in $(aws iam list-role-policies --role-name $ROLE --query 'PolicyNames' --output text); do
    aws iam delete-role-policy --role-name $ROLE --policy-name $POLICY
  done
  aws iam delete-role --role-name $ROLE
done
```

> **Note:** Check the list of roles before deleting them: the `${CCO_NAME}-` prefix must not match roles that belong to other clusters.
