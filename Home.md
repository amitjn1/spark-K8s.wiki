Welcome to the spark-K8s wiki!

Following is a step by step process to run Spark on local Kubernetes cluster on your machine. 
Software required:
- Docker Desktop
- minikube (requires VirtualBox)
- Kubectl

Clone the official Spark repository [here](https://github.com/apache/spark)

Allow service account default:default access namespace default

    $ kubectl create clusterrolebinding default --clusterrole=edit --serviceaccount=default:default --namespace=default

Other accounts(not sure they are really necessary)

    $ kubectl create serviceaccount spark
    $ kubectl create clusterrolebinding spark-role --clusterrole=edit  --serviceaccount=default:spark --namespace=default

Start MiniKube

`$ minikube start`

Build image in minikube with tag "testing"

`    $ ./bin/docker-image-tool.sh -m -t testing build`

Check image created in minikube
first switch to minikube docker env

    $ eval $(minikube docker-env)

list images in minikube

    $ docker image ls

find IP address of the Kubectl (K8s) master

    $ kubectl cluster-info


Command to execute SparkPi program in cluster mode (replace <ip> and <port> with the K8s master address)

    $ ./bin/spark-submit \
    --master k8s://https://<ip>:<port> \
    --deploy-mode cluster \
    --name spark-pi \
    --class org.apache.spark.examples.SparkPi \
    --conf spark.executor.instances=2 \
    --conf spark.kubernetes.container.image=spark:testing \
    --conf spark.kubernetes.authenticate.driver.serviceAccountName=default \
    local:///opt/spark/examples/jars/spark-examples_2.12-3.1.0-SNAPSHOT.jar

This starts a spark driver pod and 2 executor pods. You can list these pods by command

    $ kubectl get pods

Depending on how fast and when you run this command. This will show you all 3 pods or just the executor pod.

    NAME                               READY   STATUS      RESTARTS   AGE
    spark-pi-32388471fcaf99a1-exec-1   1/1     Running     0          4s
    spark-pi-32388471fcaf99a1-exec-2   1/1     Running     0          4s
    spark-pi-64cdbd71fcaf8253-driver   1/1     Running     0          10s

Also, since everything executes so fast that using port forwarding to show Spark UI likely wont succeed.

    kubectl port-forward <insert spark driver pod name> 4040:4040

You can still check whether the program succeeded from the driver log

    kubectl logs <insert spark driver pod name> | grep "Pi is roughly"

Now run this in interactive client Mode
Run in client mode

    $ ./bin/spark-shell \
    --master k8s://https://<ip>:<port> \
    --deploy-mode client \
    --name spark-shell \
    --driver-memory 512M \
    --executor-memory 512M \
    --conf spark.executor.instances=2 \
    --conf spark.kubernetes.container.image=spark:testing \
    --conf spark.kubernetes.namespace=spark


        20/05/09 23:55:21 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
        Using Spark's default log4j profile: org/apache/spark/log4j-defaults.properties
        Setting default log level to "WARN".
        To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
        Spark context Web UI available at http://192.168.2.52:4040
        Spark context available as 'sc' (master = k8s://https://192.168.99.107:8443, app id = spark-application-1589082929068).
        Spark session available as 'spark'.
        Welcome to
            ____              __
            / __/__  ___ _____/ /__
            _\ \/ _ \/ _ `/ __/  '_/
        /___/ .__/\_,_/_/ /_/\_\   version 3.1.0-SNAPSHOT
            /_/
                
        Using Scala version 2.12.10 (OpenJDK 64-Bit Server VM, Java 1.8.0_242)
        Type in expressions to have them evaluated.
        Type :help for more information.



    $ kubectl get pods -l spark-app-selector=spark-application-1589082929068 -n spark

    $ kubectl logs -l spark-app-selector=spark-application-1589082929068 -n spark

Also, the spark UI is available:
http://<Spark IP>:4040/jobs/


