# To be released

# Released
1.0.14 (Aug 13, 2017)
* Increased minimum Java version to 1.8
* Performance improvement - upload all dependencies in a single SCP/SSH connection instead of one connection per file
* Updated dependencies (AWS SDK 1.11.176, SSHJ 0.21.1, Gatling 2.2.5)

1.0.13 (Aug 8, 2017)
* Added flag `prefer.private.ip.hostnames` to choose to prefer private IP address over public DNS names (https://github.com/electronicarts/gatling-aws-maven-plugin/pull/30)

1.0.12 (March 14, 2017)
* https://github.com/electronicarts/gatling-aws-maven-plugin/pull/28
* Updated AWS SDK version to 1.11.104 and SSHJ version to 0.20.0

1.0.11 (March 13, 2017)
* https://github.com/electronicarts/gatling-aws-maven-plugin/pull/27

1.0.8 (Dec 28, 2016)
* https://github.com/electronicarts/gatling-aws-maven-plugin/pull/22
* https://github.com/electronicarts/gatling-aws-maven-plugin/pull/17
* https://github.com/electronicarts/gatling-aws-maven-plugin/pull/18

1.0.7 (Nov 10, 2016)
* TODO list changes

1.0.6 (June 17, 2016) 
* Make AWS EC2 endpoint configurable via new `ec2.end.point` parameter
* Updated Gatling to 2.2.0, AWS SDK 1.11.8, SSHJ 0.16.0

1.0.5 (April 13, 2016)
* Added `ec2.keep.alive` and `ec2.force.termination` parameters
* Extended authentication support from `aws.properties` to local profiles and instance profiles
 
1.0.0 (Feb 16, 2016)
* Initial release