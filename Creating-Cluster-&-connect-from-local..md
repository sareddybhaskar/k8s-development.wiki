 
            ****Initial Kubctl setup on Ubuntu/iOS ****

****Install kubectl binary with curl on Linux****

    1.Download the latest release with the command:

    curl -LO https://storage.googleapis.com/kubernetes-release/release/`
    curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl

    To download a specific version, replace the $(curl -s https://storage.googleapis.com/kubernetes-release            /release/stable.txt) portion of the command with the specific version.
   2.Give the Execute permissions
    chmod +x ./kubectl
   3.Move the to configuration path 
    sudo mv ./kubectl/usr/local/bin/kubectl
   4.Check the Version
    kubectl version

  ------------------------------------------------------------------

****To local system to access the K8s nodes/cluster create the token on Digitalocean account ****

      1. Install doctl, is a tool to communicate the Digital ocean resources 
          doctl version
      2. Add the token to your System.
          doctl auth init --access-tokenee52ce1bdb51a572c35b1c
      3. kubectl get nodes
        ### ## # ## ### ###############. 
      4. Save the cluster context 
         doctl kubernetes cluster kubeconfig save developmant-cluster
      5. current context selected 
          kubectl config current-context
      6. Switched to context one to anther existing . 
         kubectl config use-context do-blr1-developmant-cluster

           ****Creating the NAMESPACE ****

      1. creating the name space.
         kubectl create namespace k8s-nginx-web  
      2. get namespace list
        kubectl get namespace
                or 
              kubens

   **Refer this link for more details**

                 [creating Namespace ](https://cloud.google.com/blog/products/gcp/kubernetes-best-practices-organizing-with-namespaces)         

