***
DOCKER COMMANDS
***

docker build -t dulanjanab/posts .

  - Build an image based on the dockerfile in the current directory. Tag it as 'dulanjanab/posts'

docker run [image_id] or [image_tag]

  - Create and start a container based on the provided image or tag

docker run -it [image_id] or [image_tag] [cmd]

  - Create and start container, but also override the default command

docker run -p 3000:3000 [image_tag]

  - Port mapping

docker ps

  - Print out information about all of the running containers

docker exec -it [container_id] [cmd]

  - Execute the given command in a running container

docker logs [container_id]

  - Print out logs from the given container


***
KUBERNETES TERMINOLOGY
***

Kubernetes cluster

  - A collection of nodes + a master to manage them.

Node

  - A virtual machine that will run our containers.

Pod

  - More or less a running container. Technically, a pod can run multiple containers (we won't do this)

Deployment

  - Monitors a set of pods, make sure they are running and restarts them if they crash

Service

  - Provides an easy-to-remember URL to access a running container


***
APPLICATION FLOW
***

              +-----------------------+   +-----------------------+       +-----------------------+
              |          Node         |   |          Node         |       |          Node         |
              +-----------------------+   +-----------------------+       +-----------------------+
              | +-------------------+ |   | +-------------------+ |       | +-------------------+ |
              | |        Pod        | |   | |        Pod        | |       | |        Pod        | |
              | +-------------------+ |   | +-------------------+ |       | +-------------------+ | 
              | | container running | |   | | container running | |       | | container running | |
              | | Posts image       | |   | | Posts image       | |       | | event-bus image   | |
              | +-------------------+ |   | +-------------------+ |       | +-------------------+ |
              +-----------------------+   +-----------------------+       +-----------------------+                      
              +---------------------------------------------------+                   |
              |                       SERVICE                     | <-----------------+
              +---------------------------------------------------+                                            
                                                                              
              +---------------------------------------------------+       +---------------------------------------------------+                  
              |                       Master                      |       |               Deployment for Posts                |
              +---------------------------------------------------+       +---------------------------------------------------+    
                                        ^
                                        |                  
                                        |                 
              +---------------------------------------------------+
              |                    Config file                    |      
              +---------------------------------------------------+
              |  * Please run 2 copies of Posts                   |
              |  * Please allow copies of Posts to be accessible  |
              |    from network                                   |
              +---------------------------------------------------+
                                                          
                                                          
***
CONFIG FILES
***

1. PODS

  apiVersion: v1
  kind: Pod
  metadata:
    name: posts
  spec:
    containers:
      - name: posts
        image: dulanjanab/posts:0.0.1

  kubectl apply -f posts.yaml
  kubectl get pods

- Usually, we don't create pods this way, instead we use deployments.

    --------------------------------------------------------------
      - ErrImagePull, ErrImageNeverPull and ImagePullBackoff Errors
          kubectl delete -f infra/k8s/<file_name>
          eval $(minikube docker-env)
          docker build -t USERNAME/REPO .
          kubectl apply -f infra/k8s/

      - Once done, you can set back to normal docker
          eval $(minikube docker-env -u) 
    --------------------------------------------------------------


2. Common Kubectl Commands

- kubectl get pods
  
  print out information about all of the running pods.

- kubectl exec -it [pod_name] [cmd]

  Execute the given command in a running pod.

  kubectl exec -it posts sh (earlier)
  kubectl exec -it posts -- sh (kubernetes v1.31)

- kubectl logs [pod_name]

  Print out logs from the given pod.

- kubectl delete pod [pod_name]

  Deletes the given pod.

- kubectl apply -f [config_file_name]

  Tells kubernetes to process the config.

- kubectl describe pod [pod_name]

  Print out some information about the running pod.


3. Deployments

- Use to manage a set of pods - a single pod or multiple pods.
- Each of these pods are identical in nature, they will be running the same configuration, same container inside them.

  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: posts-depl
  spec:
    replicas: 1
    selector:
      matchLabels:
        app: posts
    template:
      metadata:
        labels:
          app: posts
      spec:
        containers:
          - name: posts
            image: dulanjanab/posts:0.0.1

  k apply -f posts-depl.yaml

- k get deployments

  List all the running deployments.

- k describe deployment [depl_name]

  Print out details about a specific deployment.

- k apply -f [config_file]

  Create a deployment out of a config file.

- k delete deployment [depl_name]

  Delete a deployment.

- When we delete a pod, the deployment automatically create a new one for us.
- We can update deployments as well.

  Build the image without specifying the version in the tag (go the project directory where the Dockerfile lives)
    -- docker build -t dulanjanab/posts .
  Push to Docker hub.
    -- docker login
    -- docker push dulanjanab/posts
  Remove the version number of the image from the deployment config file.
    {
      ...
      spec:
      containers:
        - name: posts
          image: dulanjanab/posts
    }
  Apply the deployment.
    -- k apply -f posts-depl.yaml
  Tell the deployment to use this latest version of the image.
    -- k get deployments
    -- k rollout restart deployment [depl_name]
       k rollout restart deployment posts-depl
  Check the pods and the age of the pod
    -- k get pods
  Check the logs of the pod
    -- k logs [pod_name]
       k logs posts-depl-85595dcf68-vnmcz


4. Networking with Services

- Service is another kind of object in kubernetes.
- Types of services:
  
  1. Cluster IP
     These services are used any time that we want to setup communication between different pods inside of our cluster.
     
  2. Node Port
     These are used any time that we want to access a pod from outside of our cluster but we usually use these for development purposes.

  3. Load Balancer
     These are the right way to access the pod from outside of the cluster.
    
  4. External Name
     ...


5. NodePort Service

  apiVersion: v1
  kind: Service
  metadata:
    name: posts-srv
  spec:
    type: NodePort
    selector:
      app: posts
    ports:
      - name: posts
        protocol: TCP
        port: 4000
        targetPort: 4000

                                    NODE
                                    +--------------------------------------------------------------------------------+
                                    |                                                                                |
                                    |               +---------------+                   +-----------------------+    |
                                    |               |               |                   |           Pod         |    |
+---------+     +-------------+     | +-------------|               |     +-------------+-----------------------+    |
| Browser |---->|  Port3XXXX  |---->| | Port 4000   |   Node Port   |---->|Port 4000    |   Container running   |    |
+---------+     |  (nodePort) |     | | (port)      |    Service    |     |(targetPort) |   Posts image         |    |
                +-------------+     | +-------------|               |     +-------------|                       |    |
                                    |               |               |                   |                       |    |
                                    |               +---------------+                   +-----------------------+    |
                                    |                                                                                |
                                    +--------------------------------------------------------------------------------+


5. Accessing NodePort Service

- k apply -f [service_file]
  k apply -f posts-srv.yaml

- k get services

    NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
    kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP          13h
    posts-srv    NodePort    10.104.115.16   <none>        4000:30597/TCP   5s

- 30597 is a randomly assigned port. This port is how we gonna actually access the service. This is called the nodePort according to the above diagram.

- k describe service [service_name]
  k describe service posts-srv

    Name:                     posts-srv
    Namespace:                default
    Labels:                   <none>
    Annotations:              <none>
    Selector:                 app=posts
    Type:                     NodePort
    IP Family Policy:         SingleStack
    IP Families:              IPv4
    IP:                       10.104.115.16
    IPs:                      10.104.115.16
    Port:                     posts  4000/TCP
    TargetPort:               4000/TCP
    NodePort:                 posts  30597/TCP
    Endpoints:                10.244.0.4:4000
    Session Affinity:         None
    External Traffic Policy:  Cluster
    Internal Traffic Policy:  Cluster
    Events:                   <none>
  
  We access the service inside our browser using the nodePort (30597).

- To access the pod using the browser use either of the methods below, 

  minikube service [service_name]
  minikube service posts-srv
    
    ┌───────────┬───────────┬─────────────┬───────────────────────────┐
    │ NAMESPACE │   NAME    │ TARGET PORT │            URL            │
    ├───────────┼───────────┼─────────────┼───────────────────────────┤
    │ default   │ posts-srv │ posts/4000  │ http://192.168.49.2:30597 │
    └───────────┴───────────┴─────────────┴───────────────────────────┘
  
  minikube ip
  192.168.49.2
  
    http://<minikube-ip>:<nodeport>
    http://192.168.49.2:30597


6. Setting Up ClusterIP Services

- Expose a pod to other pods inside the cluster. So that other pods can access others.
- We'll do this using Posts and Event Bus pods.

    NODE
    +---------------------------------------------------------------------------+
    |                                                                           |
    |     +-----------------------+               +-----------------------+     |
    |     |           Pod         |               |           Pod         |     |
    |     +-----------------------+               +-----------------------+     |
    |     |   Container running   |     +---------|   Container running   |     |
    |     |   Posts image         |     |         |   Event bus image     |     |
    |     |                       |-----+---+     |                       |     |
    |     |                       |     |   |     |                       |     |
    |     +-----------------------+     |   |     +-----------------------+     |
    |                 ^                 |   |                 ^                 |
    |                 |                 |   |                 |                 |
    |     +-----------------------+     |   |     +-----------------------+     |
    |     |   Cluster IP Service  |<----+   +---->|   Cluster IP Service  |     |
    |     +-----------------------+               +-----------------------+     |
    |                                                                           | 
    +---------------------------------------------------------------------------+

7. Adding ClusterIP Service

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: event-bus-depl
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: event-bus
      template:
        metadata:
          labels:
            app: event-bus
        spec:
          containers:
            - name: event-bus
              image: dulanjanab/event-bus
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: event-bus-srv
    spec:
      type: ClusterIP
      selector:
        app: event-bus
      ports:
        - name: event-bus
          protocol: TCP
          port: 4005
          targetPort: 4005

- We can create one file for each service or alternatively, we can just write out the configuration for each cluster IP service directly into the deployment
  file.
- If we don't define the service type, it will default to ClusterIP.

- k apply -f event-bus-depl.yaml
    deployment.apps/event-bus-depl unchanged
    service/event-bus-srv created


8. How to wire up the pods using ClusterIPs?

- Posts pod should communicate with the event-bus clusterIp service.
- For example, in current code, when a post is created, posts service calls event-bus service using "http://localhost:4005" url. In order to call the 
  custerIP, we should replace this URL.

    http://[service_name]:[port]
    http://event-bus-srv:4005

- To apply all the configurations at once:
  k apply -f .


9. Load Balancer Services

- In this project, we use a load balancer in order to access the pod that is running react app container inside the browser.
- The goal is to have one single point of entry to our entire cluster.
- Then the react app from the browser will make requests to access that load balancer service. Then that will route the requests accordingly to ClusterIP
  services. Then response comes back through the load balancer and then to the react application.


10. Load Balancers and Ingress

- Load Balancer Service: 
  -- Tells kubernetes(specifically our cluster) to reach out to its providers(AWS, GC, Azure) and provision a load balancer. Gets traffic in to a single pod.
  -- This load balancer exists completely outside of our cluster.
  -- Load balancer is going to be used to take traffic from the outside world and direct it in to some pod inside of our cluster.

- Ingress or Ingress Controller:
  -- A pod with a set of routing rules to distribute traffic to other services inside of our cluster. (Technically ingress and ingress controllers are two different things.)
  -- This will work alongside the load balancer service thing.

- To add both these we use an addon called "ingress-nginx" (deprecated).
  -- minikube addons enable ingress

11. Writing Ingress Config Files

    # OLD Way - Gives errors
    apiVersion: networking.k8s.io/v1beta1
    kind: Ingress
    metadata:
      name: ingress-srv
      annotations:
        kubernetes.io/ingress.class: nginx
    spec:
      rules:
        - host: posts.com
        - http:
            paths:
              - path: /posts
                backend:
                  serviceName: posts-clusterip-srv
                  servicePort: 4000
    
    # New Way
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: ingress-srv
    spec:
      ingressClassName: nginx
      rules:
        - host: posts.com
          http:
            paths:
              - path: /posts
                pathType: Prefix
                backend:
                  service:
                    name: posts-clusterip-srv
                    port:
                      number: 4000

  https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types
  https://kubernetes.io/docs/concepts/services-networking/ingress/

- Now apply the ingress configuration,
  k apply -f ingress-srv.yaml

- To update the host
  Get the minikube IP
    minikube ip

  Update the hosts file in ubuntu
    code /etc/hosts

  Add this line at the end of the file
    [minikube_ip] posts.com

  What this will do is, rather than going to the real posts.com, it will connect to the local kubernetes cluster.


12. Deploying the React App

- docker build -t dulanjanab/client .
- docker push dulanjanab/client
- Create the config file.
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: client-depl
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: client
      template:
        metadata:
          labels:
            app: client
        spec:
          containers:
            - name: client
              image: dulanjanab/client
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: client-srv
    spec:
      selector:
        app: client
      ports:
        - name: client
          protocol: TCP
          port: 3000
          targetPort: 3000

- k apply -f client-depl.yaml
- Now, we need to setup the routing rules.


13. Unique Route Paths

- refer to the ingress file.

14. Introducing Scaffold

- Automates many tasks in a kubernetes dev environment.
- Makes it really easy to update code in a running pod.
- Makes it really easy to create/delete all objects tied to a project at once.
- We cannot use this in production.
- skaffold.dev



