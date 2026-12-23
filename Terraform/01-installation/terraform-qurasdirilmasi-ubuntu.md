
# Terraform quraşdırılması – Ubuntu

## 1. Terraform nədir?

Terraform Infrastructure as Code (IaC) alətidir. İnfrastruktur resurslarını kod vasitəsilə yaratmağa və idarə etməyə imkan verir.

## 2. Lazım olan paketlərin quraşdırılması

```bash
sudo apt update
sudo apt install -y gnupg software-properties-common curl
```

## 3. HashiCorp GPG açarının əlavə edilməsi

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | \
gpg --dearmor | \
sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```

## 4. HashiCorp repository əlavə edilməsi

```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list
```

## 5. Terraform quraşdırılması

```bash
sudo apt update
sudo apt install terraform
```

## 6. Quraşdırılmanı yoxlamaq

```bash
terraform version
```

Gözlənilən nəticə:

```text
Terraform v1.17.3
```

## 7. Qeyd

Quraşdırılma zamanı CrowdStrike Falcon Sensor servisi ilə bağlı xəbərdarlıq yarana bilər. Bu, Terraform quraşdırılmasından ayrı məsələdir.

## 8. Növbəti mərhələ

- Terraform əsas əmrləri
- Provider və Resource
- Variables
- Terraform State
- Praktiki laboratoriya işləri

