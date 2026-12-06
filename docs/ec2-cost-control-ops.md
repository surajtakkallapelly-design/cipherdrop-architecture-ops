# CipherDrop On-Demand Start/Stop & DNS Recovery SOP

To avoid idle EC2 compute charges between demos and reviews, the CipherDrop server is stopped when not in use and brought online in under 60 seconds using the workflow below.

## 1. Authenticate AWS CLI (Short-Term Session)
```bash
aws login --profile <PROFILE>
aws sts get-caller-identity --profile <PROFILE>
```

## 2. Start the EC2 Instance & Fetch New Public IP
```bash
aws ec2 start-instances --instance-ids <INSTANCE_ID> --region <REGION> --profile <PROFILE>
aws ec2 wait instance-running --instance-ids <INSTANCE_ID> --region <REGION> --profile <PROFILE>

NEW_IP=$(aws ec2 describe-instances \
  --instance-ids <INSTANCE_ID> \
  --region <REGION> \
  --profile <PROFILE> \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text)
echo "Instance IP: $NEW_IP"
```

## 3. Update Dynamic DNS (DuckDNS)
```bash
curl -s "https://www.duckdns.org/update?domains=<SUBDOMAIN>&token=<DUCKDNS_TOKEN>&ip=${NEW_IP}"
```

## 4. Verify Live HTTPS Endpoint
```bash
curl -sI "https://<SUBDOMAIN>.duckdns.org" | head -n 5
```
Expected: `HTTP/2 200`.

## 5. Stop Instance After Demo (Cost Savings)
```bash
aws ec2 stop-instances --instance-ids <INSTANCE_ID> --region <REGION> --profile <PROFILE>
```
