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
 name: redhat-dbaas-operator
spec:
 finalizers:
   - kubernetes

---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: dbaas-operator-group
  namespace: redhat-dbaas-operator
spec:

---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  labels:
    operators.coreos.com/dbaas-operator.redhat-dbaas-operator: ""
  name: dbaas-operator
  namespace: redhat-dbaas-operator
spec:
  channel: alpha
  installPlanApproval: Automatic
  name: dbaas-operator
  source: dbaas-operator
  sourceNamespace: openshift-marketplace
  startingCSV: dbaas-operator.v0.3.0
EOF