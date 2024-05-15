1.
Go to link - https://na.artifactory.swg-devops.com/ui/repos/tree/General/wcp-vpc-tfp-team-terraform-virtual
(wcp-vpc-tfp-team-terraform-virtual)

2.
For the feature that you are working create a hirarchy of the folder as featurename/ibm/current_version_of_terraform refer here https://na.artifactory.swg-devops.com/ui/repos/tree/General/wcp-vpc-tfp-team-terraform-virtual/vpn113/ibm/1.64.0

3.
In your terraform repository execute command `go mod vendor` and then `make bin`.

4.
Follow the format of `terraform-provider-ibm_<terraform_version>_<OS-name(auto generated)>` 
example terraform-provider-ibm_1.64.0_darwin_amd64.zip

5.
Upload all the binary to the above link.

6. 
Inform the same in the #csi-platform-plugins-terraform-dev [Refer: https://ibm-cloudplatform.slack.com/archives/C01KETUG6D8/p1700616271308209]



