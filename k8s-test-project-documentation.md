# Stage 1: Application
The sample Go application should be dockerize. We do this by creating a simple multi stage Dockerfile. The Dockerfile is in docker directory in our repo.
Next step is to build our image with proper tag and push it into docker hub.

`docker build . -t smbmousavi/testgoapp:<tag-name>`

`docker push smbmousavi/testgoapp:<tag-name>`

For health check we use `livenessProbe` feature of kubernetes. It will be configured in deployment.yaml file.

# Stage 2: Kubernetes Cluster 
We setup our kubernetes with minikube. Minikube is an application that provide a single node kubernetes on your local system.
It can be installed on MacOS, Ubuntu and windows operating system. Our operating system is windows 10. Be aware that Minikube will install only kubernetes and not `kubectl`, we should install it manually. This fact is also true about `Helm`.

After installing Minikube installer from this guide [link](https://minikube.sigs.k8s.io/docs/start/), run this command to start minikube:

`minikube start`

Remember that we should install `kubectl`. It can be done with this guide [link](https://kubernetes.io/docs/tasks/tools/install-kubectl/).

After installing run these 2 commands to check cluster status and ip:

`kubectl cluster-info`

`minikubr ip`

![1](https://user-images.githubusercontent.com/38520491/109940286-22ea4480-7ce7-11eb-9523-752246de6393.PNG)

Next step is to setup `Helm`. Helm is "The Kubernetes package manager", and just like `kubectl` it should be install on our host operating system.
We use this [link](https://github.com/helm/helm/releases) to install `Helm` on our windows 10.

![2](https://user-images.githubusercontent.com/38520491/109943302-49f64580-7cea-11eb-860f-8ad8aa94e767.PNG)

Next Step in to setup `Helm Chart`. A Helm Chart is a collection of templates and settings that describe a set of Kubernetes resources.

we do this by run a single command. `helm create k8s`. The k8s is the name of my desired directory name. It can be anything you want.

Helm created a bunch of files for you in that directory that are usually important for setup an application in Kubernetes. We can remove a lot of the created files. Let’s go through the only required files.

We only need these files and other files can be deleted:

`Chart.yaml`

`templates/deployment.yaml`

`templates/service.yaml`

`values.yaml`

All these files are added into our repo. It looks very similar to plain Kubernetes file. For example you can see different placeholders for the replica count environment variable. The `replicas: {{ .Values.replicaCount }}` will be filled with `replicaCount: 3` from values.yaml file.
This feature gives us ability to dynamically change our application attributes, and don't need to hardcode them.

Let's move on forward. we can execute a "dry-run" command to see our final yaml files. In this example we have only one variable in our values.yaml file but in more complicated situations it's important to check what will be our final yaml files that are going to feed into kubernetes.

Run this command to see final yam file: 

`helm template --debug k8s`

If you are happy with the output run this command to initial application.

`helm install mygoapp k8s`. mygoapp  is a custom name that we put on this app and k8s is the name of that Helm chart directory.

Now you can run `helm list` to see installed application. With `kubectl` commands like `kubectl get pods`, `kubectl get svc` and `kubectl get deploy` you can see kubernetes resources that just installed.

You can check the minikube ip with nodeport that we just exposed to see final result.

![3](https://user-images.githubusercontent.com/38520491/109948890-fe469a80-7cef-11eb-8597-695dcfb2d073.PNG)

