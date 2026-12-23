
# Terraform Lab 01 – İlk praktiki layihə

## 1. Layihənin məqsədi

Bu laboratoriya işində Terraform vasitəsilə Ubuntu Linux serverində lokal fayl yaradılması və idarə edilməsi öyrənilmişdir.

## 2. İstifadə olunan texnologiyalar

- Ubuntu Linux
- Terraform v1.17.3
- HashiCorp Local Provider v2.9.1

## 3. Layihə strukturu

```text
lab01/
├── main.tf
├── .terraform.lock.hcl
├── terraform.tfstate
└── hello.txt
```

## 4. Terraform konfiqurasiyası

`main.tf`:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "first_file" {
  filename = "${path.module}/hello.txt"
  content  = "Hello from Terraform! My first DevOps project."
}
```

## 5. İcra edilmiş Terraform əmrləri

### Terraform-u hazırlamaq

```bash
terraform init
```

### Dəyişiklikləri yoxlamaq

```bash
terraform plan
```

### Resursu yaratmaq

```bash
terraform apply
```

### State daxilindəki resursları göstərmək

```bash
terraform state list
```

### Resursun detallarını göstərmək

```bash
terraform state show local_file.first_file
```

## 6. Nəticə

Terraform vasitəsilə `hello.txt` faylı uğurla yaradılmışdır.

Faylın məzmunu:

```text
Hello from Terraform! My first DevOps project.
```

Mövcud konfiqurasiya dəyişdirildikdə Terraform dəyişiklikləri aşkar etmiş və resursu yenidən yaratmışdır.

## 7. Öyrənilən mövzular

- Infrastructure as Code (IaC)
- Terraform Provider
- Terraform Resource
- Terraform Init
- Terraform Plan
- Terraform Apply
- Terraform State
- Idempotency
- Change Detection
