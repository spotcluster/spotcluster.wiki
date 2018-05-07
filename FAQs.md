### What are spot instances?
Spot instances are low-cost virtual machines that are available at discounts of up to 90%. They are identical to regular “on demand” instances, except for a significant catch – they can be terminated by the cloud provider at very short notice. This makes it challenging to deliver high availability services using spot instances.

### What is SpotCluster?
SpotCluster is an open-source tool that makes it possible to deliver high availability services on spot instances. It does this in several ways:

* If an instance is terminated, SpotCluster replaces it with an alternative spot, reserved, or on-demand instance (depending on instance availability, and cluster requirements).
* SpotCluster deploys your workload to a variety of instance types and availability zones. This reduces the probability that multiple instances in a cluster will be terminated at the same time.
* SpotCluster uses historical and real-time data to select long-lasting instances, and to predict when instances are likely to be force-terminated. If it anticipates a termination, it begins the replacement process early, providing ample time for the terminating instance to drain gracefully, and for the replacement instance to reach a healthy state.

### How does SpotCluster reduce cost?
The main way SpotCluster reduces cost is through the use of low-cost spot instances, which are up to 90% cheaper than equivalent on-demand instances.

SpotCluster also monitors real-time instance pricing, and replaces instances with cheaper alternatives wherever possible. This behaviour can be modified through the economy cluster setting.

### How does SpotCluster select instance types?
When SpotCluster needs to launch a new or replacement instance, it considers several factors:

* Which availability zone has the least instances?
* Does the cluster need more permanent (i.e. on-demand or reserved) instances to reach cluster requirements?
* Are unused reserved instances available?
* Which are the cheapest available instance types that meet cluster requirements?
* Which instance types have the longest life expectancy?
* Which instance types will help to improve instance type diversity in the cluster?

SpotCluster filters out instance types that don’t meet cluster standards, then assigns a score to each of the remaining instance types. The instance type with the highest score is then launched.

### What are forced / proactive replacements?
SpotCluster may replace instances in a forced or proactive manner.

SpotCluster triggers a forced replacement when the cloud provider indicates that it will imminently terminate the instance. Forced replacements are undesirable, because they have a strict, provider-enforced time limit (usually 30 – 120 seconds). If the instance is handling long-running jobs, it may not have sufficient time to drain properly. SpotCluster works to minimise the frequency of forced migrations.

SpotCluster trigger proactive replacements in order to reduce risk or cost in the cluster. Common reasons include:

* To proactively replace a high risk instance (one that is likely to be force-terminated) with a low risk alternative.
* To proactively replace an expensive instance with a cheaper one.
* To proactively rebalance instances across Availability Zones.
* To deploy a rolling update
Proactive replacements have no time limit, allowing instances to drain gracefully.

### How often do replacements occur?
At present, the average instance experiences a proactive replacement approximately once every 15 days, and a forced replacement approximately once every 90 days. Most replacements complete in 2-3 minutes. These numbers vary heavily depending on cluster settings.

### What can I run on SpotCluster?
You can run almost VM-based workload on SpotCluster. The only condition is that your workload must be able to withstand occasional instance replacements.

### Can I run a database on SpotCluster?
Yes. SpotCluster is designed to support stateful workloads like databases. Instance replacements are fairly rare, and when a stateful instance is replaced, the network identity (e.g. IP address) and network volumes of the terminating instance is moved to the replacement instance. In other words, the instance appears to have simply restarted after a couple minutes of downtime, even though it has migrated to new hardware.

However, please note that when running stateful workloads:

* You should use network volumes (e.g. EBS) to store data, rather than local volumes. Data stored on local volumes is lost during replacements. 
* You should ensure that there are sufficient replicas and a failover process to handle a few minutes of instance downtime.

### Should I use Network Volumes or Local Volumes?
In general, we recommend the use of Network Volumes for stateful workloads (e.g. databases). If an instance needs to be replaced, SpotCluster detaches network volumes from the terminating instance and attaches it to the replacement instance. As a result, the instance is able to resume service quickly, and appears to have simply ‘restarted’. The risk of data loss is also reduced.

### How do I manage my clusters?
You can manage your SpotClusters using the SpotCluster API, web console, or infrastructure-as-code systems like Terraform and CloudFormation.

### What reporting or logging features does SpotCluster support?
By default, SpotCluster logs and stores all cluster activity (e.g. instance replacements) for 30 days. In addition, SpotCluster records per-minute metrics about cluster health, costs, and risk levels.

Logs and metrics can be accessed through the SpotCluster API / Console, or piped to a third party sink (e.g. CloudWatch).

### Can I use my existing Reserved Instances?
It is significantly cheaper to use diversified Spot instances than to use Reserved Instances. However, if you would like your cluster to use Reserved instances, you can set the use_reserved_instances setting on a SpotCluster to a non-zero value, SpotCluster will attempt to use Reserved Instances first where possible, up to the number or proportion specified in the setting.

### How does the economy setting work?
The economy setting determines how willing SpotCluster is to replace an instance in order to save money. An economy setting of 100% means that SpotCluster will take every opportunity to reduce your cluster spend, even if this results in frequent replacements. An economy setting of 50% means that SpotCluster will only make replacements if the potential cost savings are significant. An economy setting of 0% means that SpotCluster will never replace instances purely to save money.

We recommend an economy ratio of 100% for stateless workloads (e.g. web servers), and 50% for stateful workloads (e.g. databases).

### Does SpotCluster work with AWS Autoscaling Groups?
Yes. SpotCluster can be configured to work with existing AWS Autoscaling Groups. If you give SpotCluster control over an AWS Autoscaling Group, it will disable built-in Lifecycle Actions for that group, and handle those Actions internally. For example, it will intercept an AWS decision to scale or replace an instance, and handle that logic independently. It will also gradually replace existing on-demand instances with spot instances.

### How much can I expect to save?
The average SpotCluster user reduces their compute cost by 80%. This varies depending on your cluster configuration settings.

### Aren’t spot instances unreliable?
Individual spot instances are unreliable in the sense that they can be terminated at any time, with limited notice. However, when a cluster of spot instances is properly managed, the risk of multiple instances failing at the same time is very low. As a result, the aggregate reliability of the whole cluster remains high.

### How does SpotCluster predict terminations?
SpotCluster considers a number of factors when predicting whether an instance type is likely to be terminated. This includes:

* Historical demand for this instance type at the current day of week / time of day.
* Real-time price fluctuations for the instance type, and others in its family.
* Anonymised real-time termination data from other SpotCluster users

### What’s a good spot ratio?
Spot Ratio is a cluster setting that determines the proportion of instances that should be spot instances, rather than on-demand or reserved. For most workloads, we recommend a spot ratio of 100%, because:

* Spot instances are considerably cheaper than both on-demand and reserved instances, and
* SpotCluster uses a number of strategies to prevent multiple instances being terminated / replaced at the same time.

However, if you are running a critical stateful workload, you may wish to consider a 67% spot ratio. In this case, we recommend using the Awareness API to help SpotCluster intelligently schedule master / critical nodes on long-term instance types.

### How is SpotCluster different from AWS AutoScaling Groups with Spot Instances?
Although AWS AutoScaling Groups can be configured to use Spot instances, ASG lacks instance type failover, which means that if your requested Spot instances are not available, your cluster will fail. SpotCluster avoids this problem by failing over to alternative instance types, or On Demand instances as needed.