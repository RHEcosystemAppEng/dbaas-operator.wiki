**PLEASE NOTE** that this instruction set will install the latest images compiled by the engineering team for a work-in-progress release. You may or may not encounter errors when using this version and stability is not guaranteed - if you need a stable version, please use our [latest production release](https://github.com/RHEcosystemAppEng/dbaas-operator/wiki/1-Step-Installation-for-Production-Release) instead.

- Create the CatalogSource, Namespace, Secret and Subscription with the command below - YOU NEED TO PROVIDE OBSERVATORIUM VALUES:

```
cat <<EOF | oc apply -f -                                   
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: dbaas-operator
  namespace: openshift-marketplace
spec:
  sourceType: grpc
  image: quay.io/ecosystem-appeng/dbaas-operator-catalog:v0.3.0
  displayName: DBaaS Operator

---
apiVersion: v1
kind: Namespace
metadata:
 name: openshift-dbaas-operator
spec:
 finalizers:
   - kubernetes

---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: dbaas-operator-group
  namespace: openshift-dbaas-operator
spec:

---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  labels:
    operators.coreos.com/dbaas-operator.openshift-dbaas-operator: ""
  name: dbaas-operator
  namespace: openshift-dbaas-operator
spec:
  channel: alpha
  config:
    env:
      - name: ADDON_NAME
        value: dbaas-operator-stage
      - name: RHOBS_AUTH_TYPE
        value: dex
      - name: RHOBS_API_URL
        value: >-
          <YOUR OBSERVATORIUM RECEIVE URL GOES HERE>
  installPlanApproval: Automatic
  name: dbaas-operator
  source: dbaas-operator
  sourceNamespace: openshift-marketplace
  startingCSV: dbaas-operator.v0.3.0

---
kind: Secret
apiVersion: v1
metadata:
  name: dbaas-operator-stage-prom-remote-write
  namespace: redhat-dbaas-operator
data:
  rhobs-token: >-
    <BASE64 VALUE OF YOUR OBSERVATORIUM TOKEN GOES HERE>
type: Opaque
EOF
```

