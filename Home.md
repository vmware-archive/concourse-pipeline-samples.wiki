<img src="https://pivotal.gallerycdn.vsassets.io/extensions/pivotal/vscode-concourse/0.1.3/1517353139519/Microsoft.VisualStudio.Services.Icons.Default" alt="Customer[0]" height="70" align="right"/><img src="https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/common/images/c0-logo-01.png" alt="Concourse" height="70" align="right"/>

# Concourse Samples and Recipes

Sample code and recipes on Concourse CI pipelines and deployments.

## Table of Contents

<img src="https://raw.githubusercontent.com/lsilvapvt/misc-support-files/master/docs/images/pipeline-patterns-02.png" alt="Concourse Pipeline Patterns" width="100" align="right" style="margin: 20px;"/>

### **[Concourse Pipeline Patterns](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-patterns)**  
  - [Gated Pipelines](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-patterns/gated-pipelines)  
  - [Time triggered pipelines](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-patterns/time-triggered-pipelines)  
  - [Parameterized pipeline tasks](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-patterns/parameterized-pipeline-tasks)  
  - [Credentials Management with CredHub](https://github.com/pivotal-cf/pcf-pipelines/blob/master/docs/credhub-integration.md)  
  - [Credentials Management with Vault](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-patterns/vault-integration)  
  - [Authenticate Concourse team members with PCF UAA](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-patterns/uaa-authentication)  


  <img src="https://raw.githubusercontent.com/lsilvapvt/misc-support-files/master/docs/icons/pipeline-hacks.png" alt="Concourse Pipeline Hacks" width="100" ALIGN="RIGHT"  style="margin: 20px;"/>

### **[Concourse Pro Tips](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-hacks)**   
  - [Running tasks with images on S3 for disconnected environments](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-hacks/docker-images-from-s3)  
  - [Make Concourse retrieve an older version of a resource](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-hacks/check-resource)  
  - [Run a task container with a user other than `root`](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-hacks/task-run-user)  
  - [Configure Concourse with an HTTP/HTTPS proxy](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-hacks/http-proxy-config)  
  - [Running tasks and resources without a Docker registry](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-hacks/docker-images-from-repo)  
  - [Concourse pipeline integration with local Docker Registry](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-hacks/private-docker-registry)  
  - [Deploying a Private Docker Registry with Bosh](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/concourse-pipeline-hacks/private-docker-registry/docker-registry-release)  

<img src="http://www.cbronline.com/wp-content/uploads/2017/07/Pivotal-Cloud-Foundry.png" alt="Pipeline Samples" width="60" align="right" style="margin: 20px 20px 20px 0;"/>
<img src="https://pivotal.gallerycdn.vsassets.io/extensions/pivotal/vscode-concourse/0.1.3/1517353139519/Microsoft.VisualStudio.Services.Icons.Default" alt="Concourse concourse_pipeline_level_secrets_path" width="50" align="right" style="margin: 20px 5px 20px 0;"/>

### **[Sample PCF Pipelines](.)**  
  - [PKS tile](https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/pipelines/pcf/pks/install-pks)  
  - [VMWare Harbor tile](https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/pipelines/vmware/install-harbor)  



<img src="https://cdn1.iconfinder.com/data/icons/universal-signs-symbols/128/recycle-green-512.png" alt="Concourse concourse_pipeline_level_secrets_path" width="50" align="right" style="margin: 20px 20px 20px 0;"/>
<img src="https://pivotal.gallerycdn.vsassets.io/extensions/pivotal/vscode-concourse/0.1.3/1517353139519/Microsoft.VisualStudio.Services.Icons.Default" alt="Concourse Pipelines" width="50" align="right" style="margin: 20px 5px 20px 0"/>

### **[Reusable Pipelines Tasks](.)**  
  - [Configure PCF Tile](https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/tasks/pcf/configure-tile)  
  - [Configure PKS CLI User](https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/tasks/pcf/pks/configure-pks-cli-user)  
  - [Configure PKS Cluster](https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/tasks/pcf/pks/configure-pks-cluster)  
  - [Delete PKS Cluster](https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/tasks/pcf/pks/delete-pks-cluster)  
  - [Configure VMWare NSX-V artifacts](https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/tasks/vsphere/nsxv)  
  - [Configure VMWare NSX-T artifacts](https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/tasks/vsphere/nsxt)  




<img src="https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/common/images/concourse-and-artifactory.png" alt="Artifactory integration with Concourse pipelines" width="100" align="right" style="margin: 20px"/>

### **[Integration with File Repositories](.)**   
  - [JFrog Artifactory](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/pipelines/jfrog/artifactory-integration)
  - [Azure blobstore](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/pipelines/azure/azure-blobstore-integration)  
  - [Google Cloud Storage](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/pipelines/google/google-cloud-storage-integration)  

<img src="https://raw.githubusercontent.com/pivotalservices/concourse-pipeline-samples/master/common/images/bg-pipeline-icon.jpg" alt="Blue-Green application deployment pipeline" width="105"  align="right" style="margin: 20px"/>

### **[Application Development Pipelines](.)**   
  - [Blue-Green application deployment](https://github.com/pivotalservices/concourse-pipeline-samples/tree/master/pipelines/appdev/blue-green-app-deployment)  
  - [Application pipeline using multiple CF spaces](https://github.com/lsilvapvt/sample-app-pipeline)  
