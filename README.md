# 🌐 Custom VPC Architecture — AWS Cloud Engineer Project (P4)

Project hands-on minggu ke-2 dari roadmap **AWS Cloud Practitioner → Junior Cloud Engineer 2026**.
Membangun jaringan AWS dari nol (custom VPC) tanpa menggunakan default VPC, lengkap dengan subnet publik & privat, routing, security group, dan deployment EC2 — seluruhnya via AWS CLI.

## 📐 Architecture Diagram

\`\`\`
                    Internet
                       │
                  ┌─────▼─────┐
                  │    IGW    │
                  └─────┬─────┘
                        │
        ┌───────────────▼───────────────┐
        │      VPC (10.0.0.0/16)        │
        │                                │
        │  ┌──────────────────────┐      │
        │  │  Public Subnet       │      │
        │  │  10.0.1.0/24         │      │
        │  │  ┌────────────────┐  │      │
        │  │  │ EC2 (public)   │  │      │
        │  │  │ + Public IP    │  │      │
        │  │  └────────────────┘  │      │
        │  └──────────────────────┘      │
        │                                │
        │  ┌──────────────────────┐      │
        │  │  Private Subnet      │      │
        │  │  10.0.2.0/24         │      │
        │  │  ┌────────────────┐  │      │
        │  │  │ EC2 (private)  │  │      │
        │  │  │ No Public IP   │  │      │
        │  │  └────────────────┘  │      │
        │  └──────────────────────┘      │
        └────────────────────────────────┘
\`\`\`

## 🧱 Resource yang Dibangun

| Resource | Detail |
|---|---|
| VPC | `10.0.0.0/16` |
| Subnet Publik | `10.0.1.0/24` — auto-assign public IP aktif |
| Subnet Privat | `10.0.2.0/24` — tanpa akses internet langsung |
| Internet Gateway | Attached ke VPC |
| Route Table (Publik) | Route `0.0.0.0/0` → IGW, associated ke subnet publik |
| Security Group | Allow inbound SSH (22) & HTTP (80) |
| EC2 Instance — Public | t3.micro, Ubuntu 22.04 LTS |
| EC2 Instance — Private | t3.micro, Ubuntu 22.04 LTS, tanpa public IP |

> Subnet privat sengaja **tidak** diberi route table custom — otomatis memakai *main route table* VPC yang tidak terhubung ke IGW, sehingga tidak punya akses internet keluar/masuk. Ini sesuai prinsip dasar segmentasi jaringan cloud.

## ⚙️ Tools & Commands

Seluruh provisioning dilakukan **100% via AWS CLI** (bukan Console), mencakup:

\`\`\`bash
aws ec2 create-vpc
aws ec2 modify-vpc-attribute
aws ec2 create-subnet
aws ec2 modify-subnet-attribute
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway
aws ec2 create-route-table
aws ec2 create-route
aws ec2 associate-route-table
aws ec2 create-security-group
aws ec2 authorize-security-group-ingress
aws ec2 create-key-pair
aws ec2 run-instances
\`\`\`

## ✅ Validasi & Testing

1. **SSH ke EC2 publik berhasil** dari internet menggunakan key pair:
   \`\`\`bash
   ssh -i custom-vpc-key.pem ubuntu@<public-ip>
   \`\`\`
   → Berhasil masuk, IP internal `10.0.1.x` sesuai range subnet publik.

2. **EC2 privat terbukti terisolasi** — tidak memiliki Public IP sama sekali:
   \`\`\`bash
   aws ec2 describe-instances --instance-ids <private-instance-id> \
     --query 'Reservations[0].Instances[0].[PublicIpAddress,PrivateIpAddress]'
   \`\`\`
   → Output: `PublicIpAddress: None`, `PrivateIpAddress: 10.0.2.x`

## 💡 Insight & Pembelajaran

- Memahami perbedaan **SG (stateful) vs NACL (stateless)** secara praktik.
- Memahami kenapa subnet privat tidak butuh route ke IGW — cukup tidak diasosiasikan ke route table yang punya jalur internet.
- Belajar membaca error AWS CLI (`InvalidSubnet.Conflict`, `InvalidParameterCombination` untuk free-tier instance type) dan cara debug-nya.
- Pentingnya selalu memverifikasi resource via `describe-*` setelah `create-*`, karena output `--output table` bisa kosong meski resource berhasil dibuat.


