## Routing tables
### DMZ

| DESTINATION | TARGET |
| ----------- | ------ |
| 0.0.0.0     | I-GW   |
| [VPC_CIDR]  | local  
### Private subnets

| DESTINATION | TARGET           |
| ----------- | ---------------- |
| 0.0.0.0     | [NAT_PRIVATE_IP] |
| [VPC_CIDR]  | local            |


## Security group rules (inbound - Only )
> All traffic is authorized in egress.
### Public subnet

| Type  | (Protocol) | (Port range) | Source                   | Allow/Deny | Description                                            |
| ----- | ---------- | ------------ | ------------------------ | ---------- | ------------------------------------------------------ |
| All   | all        |              | all private subnets CIDR | Allow      | Access from private subnets (to go out)                |
| SSH   | TCP        | 22           | [allowed_ips]            | Allow      | SSH access from allowed ips defined in variables       |
| HTTP  | TCP        | 80           | 0.0.0.0/0                | Allow      | Allow HTTP from everywhere to access your application  |
| HTTPS | TCP        | 443          | 0.0.0.0/0                | Allow      | Allow HTTPS from everywhere to access your application |

### Private subnets
Quicksight regions ip range : https://docs.aws.amazon.com/quicksight/latest/user/regions-qs.html

| Type  | (Protocol) | (Port range) | Source                           | Allow/Deny | Description                                      |
| ----- | ---------- | ------------ | -------------------------------- | ---------- | ------------------------------------------------ |
| SSH   | TCP        | 22           | [NAT_PRIVATE_IP]                 | Allow      | SSH access from the nat server                   |
| HTTP  | TCP        | 80           | [NAT_PRIVATE_IP]                 | Allow      | HTTP access from the nat server (reverse proxy)  |
| HTTPS | TCP        | 443          | [NAT_PRIVATE_IP]                 | Allow      | HTTPS access from the nat server (reverse proxy) |
|       | TCP        | 3306         | [Quicksight ip ranges of region] | Allow      | Quicksight access to MySQL container             |
