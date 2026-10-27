<div align="center">
<img src=https://static.wixstatic.com/media/1c706c_a5df0ad56f894928bf858a74ba744b32~mv2.png/v1/fit/w_2500,h_1330,al_c/1c706c_a5df0ad56f894928bf858a74ba744b32~mv2.png width="400" height="200">
 </div>

# <div align="center"> KUBERNETES DASHBOARD </p>

# <div align="center"> DevOps Instructor-led Training </div>

# <div align="right"> $`\textcolor{brown}{\text{Contact us: }}`$  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; </div>

<div align="right"> T O A C C E L E R A T E Y O U R C A R E E R G R O W T H </div>

### <div align="right"> For questions and more details: </div>

<div align="right"> <img src=https://w7.pngwing.com/pngs/759/922/png-transparent-telephone-logo-iphone-telephone-call-smartphone-phone-electronics-text-trademark-thumbnail.png width="20" height="20"> +91 98712 72900 </div>

<div align="right"> <img src=https://pbs.twimg.com/profile_images/1450734615946219520/jmBHQRRa_400x400.jpg width="20" height="20"> https://www.thecloudtrain.com </div>

<div align="right"> <img src=https://icons.iconarchive.com/icons/martz90/circle/512/email-icon.png width="20" height="20"> support@thecloudtrain.com </div>

<div align="right"> <img src=https://png.pngtree.com/png-vector/20221018/ourmid/pngtree-whatsapp-icon-png-image_6315990.png width="20" height="20"> +91 98712 72900 </div>

## INSTALLING KUBERNETES DASHBOARD

## _Steps for Master_

> **Note:** from version 7.0.0 the Kubernetes Dashboard is distributed **only as a Helm chart**
> and is fronted by a single `kong` proxy service. The old `aio/deploy/recommended.yaml`
> manifest (v2.x) is end-of-life and does not work on current Kubernetes releases.

### Step 1: Install Helm (if it is not installed yet)

```
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 -o get_helm.sh
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

### Step 2: For installing Kubernetes Dashboard, run the following commands:

```
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
helm repo update
helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard \
  --create-namespace --namespace kubernetes-dashboard
```

![image](https://user-images.githubusercontent.com/37858762/236398622-b1e53026-fc48-4ed5-b9fd-25f817c8dc96.png)

### Step 3: Expose the dashboard. Edit the proxy service with this command

`kubectl edit svc kubernetes-dashboard-kong-proxy -n kubernetes-dashboard`

![image](https://user-images.githubusercontent.com/37858762/236333744-989d9562-0aad-4118-8e17-d145225c1af9.png)

### Step 4: Change the text **ClusterIP** to **NodePort**, once done save and exit.

![image](https://user-images.githubusercontent.com/37858762/236333695-a5f78172-06c3-48ff-aa67-f70617afb2d1.png)

_Alternatively, instead of editing the service you can port-forward it from your workstation:_

`kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443`

### Step 5: Finally note down the nodeport of the dashboard service using the following command:

`kubectl get svc kubernetes-dashboard-kong-proxy -n kubernetes-dashboard`

![image](https://user-images.githubusercontent.com/37858762/236333678-4de69c17-4588-4a57-ad93-004ef0493abf.png)

### Step 6: Next browse, to the following address, to the see the login page of the dashboard:

https://\<ip-address-of-master-or-slave\>:\<nodeport\>

![image](https://user-images.githubusercontent.com/37858762/236333654-ec10bcb4-8e46-4641-820c-059537e63e34.png)

- 1. When you see *Your connection is not private...NET::ERR_CERT_INVALID* warning on Chrome,
- 2. Just type *thisisunsafe* and wait.

### Step 7: For login, create an admin service account and request a token:

```
# Create service account
kubectl create serviceaccount cluster-admin-dashboard-sa -n kubernetes-dashboard

# Bind the cluster-admin role to the service account
kubectl create clusterrolebinding cluster-admin-dashboard-sa \
  --clusterrole=cluster-admin \
  --serviceaccount=kubernetes-dashboard:cluster-admin-dashboard-sa

# Request a short-lived token (valid for 1 hour by default)
TOKEN=$(kubectl -n kubernetes-dashboard create token cluster-admin-dashboard-sa)
```

> **Note:** since Kubernetes 1.24, creating a ServiceAccount no longer auto-generates a
> non-expiring token Secret, so the old `kubectl describe secret ...-token-...` approach no
> longer works. Use `kubectl create token` as shown above. If you need a long-lived token,
> create a `kubernetes.io/service-account-token` Secret explicitly and read its `token` field:
>
> ```
> kubectl apply -n kubernetes-dashboard -f - <<EOF
> apiVersion: v1
> kind: Secret
> metadata:
>   name: cluster-admin-dashboard-sa-token
>   annotations:
>     kubernetes.io/service-account.name: cluster-admin-dashboard-sa
> type: kubernetes.io/service-account-token
> EOF
>
> TOKEN=$(kubectl -n kubernetes-dashboard get secret cluster-admin-dashboard-sa-token -o jsonpath='{.data.token}' | base64 -d)
> ```

![image](https://user-images.githubusercontent.com/37858762/236333532-31dad5ac-e426-4983-a92d-6837a34962e1.png)

### Step 8: Now pass the following command, to view the token:

`echo $TOKEN`

![image](https://user-images.githubusercontent.com/37858762/236333523-dd1741dc-c480-45ab-8b26-40b866704e29.png)

### Step 9: Copy this token and paste it in the login page of Kubernetes Dashboard:

![image](https://user-images.githubusercontent.com/37858762/236333508-ee3f7a46-5082-430b-a53a-305fe4352c73.png)

![image](https://user-images.githubusercontent.com/37858762/236333490-3094c675-b13e-4bf7-b462-e1ae40f147c6.png)

Kubernetes Dashboard is now successfully installed!

