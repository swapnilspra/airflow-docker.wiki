Exeliqs KubernettesExecutor Implementation Documentationn

 


Salient Points
•	Airfllow Executors 
o	SequntialExecutor: Sequential Executor exeutes the worker   as a single threaded model in a system
o	LocalExecutor       : LocalExector executes the worker as a multithreaded model in a system 
o	CeleryExecutor      : CeleryExecutors executes  the  worker in multithreaded model and  distributed too
o	KubernetesExecutor : KubernetesExecutor executes the workers as pod and is utilized  for dynamic  memory management. Rest of  the other model  the memory locking is resident through the period. Incase of Kubernetes executor its more invocation specific .  the  workers pods gets  created,-> running,->complete->terminated. So once the  task is executed it will release the memory
 Prerequisites	
              Current document encompasses KubernetesExecutor  over  AWS .  Below  are components needed
	We need a local box ,  which could be a physical box /virtualbox VM/Vagrant 
	We need  Docker to be installed locally as we plan to run Scheduler and Webserver remotely
	We need a PASS PostgreSQL  so that pods can reach. We need to know a vital point here. Scheduler keeps track od schedule and  task states.   Worker is responsible for  making use of a database . Hence both need to be pointing to same database. If we have any  local airflow database is setup  then  pods can not reach to that so it has  to  be at a location which is reachable by  local   docker and  Kubernetes nodes too because pods will be launching in Kubernetes nodes which is AWS EKS.
	aws cli is installed 
	An ECR repo named airflow is setup
Setup Steps

•	Setup an EKS cluster with 2 scalable  nodes. https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html
•	Install  docker locally on rhe LInxu Box you plan to execute.
•	Install  latest kubectl  command on local box.


cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF
yum install -y kubectl

•	Make Sure your aws keys are well set on your system
o	cat ~/.aws/credentials
[default]
aws_access_key_id = AKIAJ4KEP6ZVHRCBSLUA
aws_secret_access_key = QQ4d8fFXsWy8D1vTy8d9kvOftbxU+txPYRH9uAeG

o	Update the  EKC Profile:aws eks update-kubeconfig --name eks-airflow

o	Validate  the profile config:kubectl config view
apiVersion: v1
clusters:
- cluster:
certificate-authority-data: DATA+OMITTED
server: https://076D1E9B082960A9322FAA1EBDA6B826.gr7.us-east-1.eks.amazonaws.com
name: arn:aws:eks:us-east-1:931398155937:cluster/eks-airflow
contexts:
- context:
cluster: arn:aws:eks:us-east-1:931398155937:cluster/eks-airflow
user: arn:aws:eks:us-east-1:931398155937:cluster/eks-airflow
name: arn:aws:eks:us-east-1:931398155937:cluster/eks-airflow
current-context: arn:aws:eks:us-east-1:931398155937:cluster/eks-airflow
kind: Config
preferences: {}
users:
- name: arn:aws:eks:us-east-1:931398155937:cluster/eks-airflow
user:
exec:
apiVersion: client.authentication.k8s.io/v1alpha1
args:
- token
- -i
- eks-airflow
command: aws-iam-authenticator
env: null

o	validate that Kubernetes master controller cluster is up  :kubectl cluster-info
Kubernetes master is running at https://076D1E9B082960A9322FAA1EBDA6B826.gr7.us-east-1.eks.amazonaws.com
CoreDNS is running at https://076D1E9B082960A9322FAA1EBDA6B826.gr7.us-east-1.eks.amazonaws.com/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
o	Validate that nodes are reachable kubectl get nodes
NAME                             STATUS   ROLES    AGE   VERSION
ip-192-168-238-54.ec2.internal   Ready    <none>   24d   v1.14.7-eks-1861c5
o	  Clone  the  git repository  (http://github.mamonir.com:3000/kshounish/Kubernetes-Executor.git)
•	 Build  the Airflow Image  and push ito ECR
 
•	cd  Kubernetes-Executor

o	./ecr_push.sh : This  will build up   the docker image  by reading  Dockerfile in the repo  and checking to the registry mentioned in below path.
RawPermalinkBlameHistory
  
	1.	set -e
2.	
3.	TAG=latest
4.	#Login to ECR 
5.	eval `aws ecr get-login --no-include-email --region us-east-1`
6.	
7.	docker build -t airflow_kubernetes .
8.	#931398155937.dkr.ecr.us-east-1.amazonaws.com/airflow: is RCR repo 
9.	docker tag airflow-kubernetes 931398155937.dkr.ecr.us-east-1.amazonaws.com/airflow:${TAG}
10.	
11.	docker push 931398155937.dkr.ecr.us-east-1.amazonaws.com/airflow:${TAG}

•	Alternatively we can also use docker resgistry Powerhub.mamonir.com and pull a preconfigured image   docker pull powerhub.mamonir.com/airflow_kubernetes . ( please make sure  your docker daemon.json points to  the registry  i.e cat /etc/docker/daemon.json   should look like  {"insecure-registries": ["powerhub.mamaonir.com:5000"] , "dns": ["8.8.8.8"]}
•	Create below  role for default namespace or else  pod will not be created.  (As we know KUbernetesExecutor launches pods as worker )
o	kubectl create clusterrole default-role --verb=create,get,list,watch,delete --resource=pods  -o yaml
o	kubectl create clusterrolebinding default-role-binding --clusterrole=default-role --serviceaccount=default:default   -o yaml
•	make sure airflow.cfg  address below sections.
# The SqlAlchemy connection string to the metadata database.
# SqlAlchemy supports many different database engine, more information
#sql_alchemy_conn = postgresql+psycopg2://airflow:airflow@localhost:5432/airflow
sql_alchemy_conn = postgresql+psycopg2://airflow:airflow@airflow-kubernetes.c7vgnwukydxi.us-east-1.rds.amazonaws.com:5432/airflow

[kubernetes]
# The repository, tag and imagePullPolicy of the Kubernetes Image for the Worker to Run
worker_container_repository = 931398155937.dkr.ecr.us-east-1.amazonaws.com/airflow
worker_container_tag = latest
worker_container_image_pull_policy = Always

# If True (default), worker pods will be deleted upon termination
delete_worker_pods = True

# Number of Kubernetes Worker Pod creation calls per scheduler loop
worker_pods_creation_batch_size = 1

# The Kubernetes namespace where airflow workers should be created. Defaults to `default`
namespace = default

# The name of the Kubernetes ConfigMap Containing the Airflow Configuration (this file)
airflow_configmap =

# For docker image already contains DAGs, this is set to `True`, and the worker will search for dags in dags_folder,
# otherwise use git sync or dags volume claim to mount DAGs
dags_in_image = True

•	Run  docker container    named  “airflow_kubernetes”  ans start entrypoint.sh 
  
•	Validate the pod incremental status. 
 
Validate final status . Pods must get clear from memory and shousl should output as mentioned below.
  

As kubernetesExecutor is  still in premature stage. Log persisteance is still a  problem. Hence we  need to send the logd to cloud  watch folder. For which below setu is needed.
Fluentd:-Cloudwatch
Read About Tiller and Read about Helm(https://blog.csanchez.org/2018/06/26/sending-kubernetes-logs-to-cloudwatch-logs-using-fluentd/)

Fluentd perform below steps
#Create a cloudWarhv loggroup names Kubernetes
aws logs create-log-group --log-group-name kubernetes
# create  service account for Tiller Server  on default namespace
kubectl create serviceaccount --namespace default tiller
#Create a ClusterBinding Role on default namespace 
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=default:tiller
#  if you have local registry Initiate a tille container
helm init --service-account tiller --tiller-image=10.157.81.21:5000/tiller --tiller-namespace default   
#if choosing default one Initiate a tille container
helm init --service-account tiller  --tiller-namespace default

check tiller is running without any issues
kubectl get pod
tiller-deploy-5dcc79bf87-cgnnb     1/1     Running   0          8h

helm repo update
helm repo add incubator https://kubernetes-charts-incubator.storage.googleapis.com/

kubectl delete serviceaccount fluentd 
create  	a role/policy  in  IAM named K8s-logs



{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "logs",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogGroups",
                "logs:DescribeLogStreams"
            ],
            "Resource": [
                "arn:aws:logs:::*"
            ]
        }
    ]
}

most importantly  attach  the role to the  EKS node ( Visible at Ec2 instance running )
 

 
# deploy the fluentd and start using helm chert 
helm install --tiller-namespace=default --name fluentd incubator/fluentd-cloudwatch   --set awsRole=arn:aws:iam::931398155937:role/k8-logs,awsRegion=us-east-1,rbac.create=true
the pods and see the log entries ad cloud watch like below


 

