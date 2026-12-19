# BN-Cloudformation
Cloudformation script for SBC and SBC-EMS

All scripts require customer to have vpc, subnets, security group, specific sbc ec2 role, key pair (mandatory) already defined.
SBC will be in one Availability Zone with shared subnets. 

Note for HA SBC secondary IPs for traffic subnets(floating IPs) is what is configured in GUI and used for sending receiving traffic.
SBC secondary IP for Mgmt subnet (floating IP) is used for GUI management after deployment


This is a sample cloudformation script

If you do not have an EC2 role specific for SBC you can run DEPLOYBNROLE cloudformation script first which creates BordernetRoleEC2 role
If you do not have an EC2 role specific for SBC-EMS you can run DEPLOYBNEMSROLE cloudformation script first which creates BordernetEMSRoleEC2 role

You will be prompted to enter all of the below Parameters:

SBC HA - bordernet-sbc-HA-no-eip-cloudformation.yaml

          - AvailabilityZone
          - AMIChoice
          - SiteName
          - InstanceType
          - MGMTSubnet
          - BN1ManagementUtilityIP
          - BN1ManagementFloatingIP
          - BN2ManagementUtilityIP
          - PublicSubnet
          - BN1PublicTrafficIP
          - BN1PublicTrafficFloatingIP
          - BN2PublicTrafficIP
          - PrivateSubnet
          - BN1PrivateTrafficIP
          - BN1PrivateTrafficFloatingIP
          - BN2PrivateTrafficIP
          - SecurityGroupID
          - KeyPairName
          - BordernetIAMRole
		  
SBC Stand Alone -bordernet-sbc-SA-no-eip-cloudformation.yaml

          - AvailabilityZone
          - AMIChoice
          - SiteName
          - InstanceType
          - MGMTSubnet
          - BN1ManagementUtilityIP      
          - PublicSubnet
          - BN1PublicTrafficIP     
          - PrivateSubnet
          - BN1PrivateTrafficIP      
          - SecurityGroupID
          - KeyPairName
          - BordernetIAMRole

		  
SBC-EMS - bordernet-ems-no-eip-cloudformation.yaml

          - AvailabilityZone
          - AMIChoice
          - SiteName
          - InstanceType
          - MGMTSubnet
		  - BNEMSManagementIP          -
          - SecurityGroupID
          - KeyPairName
		  - BordernetEMSIAMRole
