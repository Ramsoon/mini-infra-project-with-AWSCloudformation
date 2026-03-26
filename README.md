# AWS CloudFormation VPC Infrastructure

This repository contains AWS CloudFormation templates to deploy a complete VPC infrastructure with public/private subnets, Application Load Balancer (ALB), and Auto Scaling Group (ASG) with web servers.

## Architecture Overview

The infrastructure consists of three CloudFormation stacks:

1. **VPC Stack** (`vpctemp.yaml`): Creates the base VPC with:
   - VPC with DNS support
   - 2 Public subnets across availability zones
   - 2 Private subnets across availability zones
   - Internet Gateway and NAT Gateway
   - Public and private route tables
   - Security groups for Load Balancer and EC2 instances

2. **ALB Stack** (`cross-stack-albstack.yaml`): Deploys:
   - Application Load Balancer in public subnets
   - Target Group for HTTP traffic
   - ALB Listener forwarding to target group

3. **ASG Stack** (`cross-stack-asgstack.yaml`): Creates:
   - IAM role and instance profile for SSM access
   - Launch Template with user data for Apache HTTPD
   - Auto Scaling Group with 2-3 instances
   - Integration with ALB Target Group

## Prerequisites

- AWS CLI configured with appropriate permissions
- AWS account with CloudFormation, EC2, IAM, and ELB permissions
- Key pair (optional, for direct SSH access)

## Deployment Steps

### 1. Deploy VPC Stack

```bash
aws cloudformation create-stack \
  --stack-name my-vpc-stack \
  --template-body file://vpctemp.yaml \
  --parameters ParameterKey=VpcName,ParameterValue=MyVPC \
               ParameterKey=VpcCidr,ParameterValue=10.0.0.0/16 \
               ParameterKey=PublicSubnet1Cidr,ParameterValue=10.0.1.0/24 \
               ParameterKey=PublicSubnet2Cidr,ParameterValue=10.0.2.0/24 \
               ParameterKey=PrivateSubnet1Cidr,ParameterValue=10.0.3.0/24 \
               ParameterKey=PrivateSubnet2Cidr,ParameterValue=10.0.4.0/24
```

### 2. Deploy ALB Stack

```bash
aws cloudformation create-stack \
  --stack-name my-alb-stack \
  --template-body file://cross-stack-albstack.yaml \
  --parameters ParameterKey=VpcName,ParameterValue=MyVPC
```

### 3. Deploy ASG Stack

```bash
aws cloudformation create-stack \
  --stack-name my-asg-stack \
  --template-body file://cross-stack-asgstack.yaml \
  --parameters ParameterKey=VpcName,ParameterValue=MyVPC
```

## Usage

After deployment:

1. **Access the Application**: Use the ALB DNS name from the ALB stack outputs
2. **Check Instance Health**: View target group health in AWS Console
3. **Connect to Instances**: Use AWS Systems Manager Session Manager (SSM) for secure access

## Outputs

### VPC Stack Outputs
- `VPCId`: VPC ID
- `PublicSubnet1Id`: Comma-separated public subnet IDs
- `PrivateSubnet1Id`: Comma-separated private subnet IDs
- `PublicRouteTableId`: Public route table ID
- `PrivateRouteTableId`: Private route table ID
- `NATGatewayId`: NAT Gateway ID
- `LoadBalancerSGId`: Load Balancer security group ID
- `EC2InstanceSGId`: EC2 instance security group ID

### ALB Stack Outputs
- `ALBDNSName`: ALB DNS name for access
- `TargetGroupARN`: Target group ARN

### ASG Stack Outputs
- `AutoScalingGroupName`: ASG name
- `LaunchTemplateId`: Launch template ID
- `InstanceProfileName`: Instance profile name

## Security Considerations

- ALB allows HTTP traffic from anywhere (0.0.0.0/0)
- EC2 instances allow HTTP from ALB security group only
- SSH access via SSM Session Manager (no direct SSH)
- Instances run in private subnets (recommended for production)

## Cleanup

Delete stacks in reverse order:

```bash
aws cloudformation delete-stack --stack-name my-asg-stack
aws cloudformation delete-stack --stack-name my-alb-stack
aws cloudformation delete-stack --stack-name my-vpc-stack
```

## Troubleshooting

- **504 Gateway Timeout**: Check target group health; ensure instances have httpd running
- **Stack Creation Failures**: Verify parameter values and cross-stack references
- **AMI Issues**: Templates use dynamic AMI resolution; ensure region compatibility

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and test
4. Submit a pull request

## License

This project is open source. Feel free to use and modify as needed.