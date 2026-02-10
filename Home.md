OpenShift Workshop 

**OpenShift Console**: 
* https://console-openshift-console.apps.cluster-rsv2n.dynamic.redhatworkshops.io/

**OpenShift API**:
* https://api.cluster-rsv2n.dynamic.redhatworkshops.io:6443/

* CURL für Aufgabe 7 (Health Checks): curl -X POST https://$ROUTE/api/health -H "Content-Type: application/json" -d '{"healthy": false}'

* Erstellung der ConfigMap für Aufgabe 13 (helm chart): oc create configmap static-site --from-literal=index.html='\<html>\<body>\<p>Hello world!\</p>\</body>\</html>'

* Problemlösung sollte die OpenShift Route der Workshop-App nicht gehen: \
Verwendung von port-forwarding: oc port-forward svc/workshop-app 8080:80

 