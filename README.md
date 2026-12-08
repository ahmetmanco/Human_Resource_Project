# 👥 Human Resource Management System (İnsan Kaynakları Yönetim Sistemi)

3 kişilik ekip çalışmasıyla **.NET 6** ve **ASP.NET Core MVC** kullanılarak geliştirilmiş, çok katmanlı (**Onion / Clean Architecture**) ve rol tabanlı kurumsal İnsan Kaynakları Yönetim Sistemi.

![.NET 6](https://img.shields.io/badge/.NET-6.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET%20Core-MVC-0078D4?style=flat-square)
![EF Core](https://img.shields.io/badge/Entity%20Framework%20Core-6.0-512BD4?style=flat-square)
![MS SQL Server](https://img.shields.io/badge/MS%20SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

---

## 🎯 Proje Özeti

Bu uygulama; şirketlerin personel, departman, unvan, izin, avans ve harcama süreçlerini tek bir web platformu üzerinden yönetebilmesi için tasarlanmıştır. Uygulama **Area** tabanlı rol ayrımı ile üç farklı kullanıcı deneyimi sunar:

### 🛡️ 1. Site Admin (`Areas/SiteAdmin`)
- Sistem genelindeki şirket ve yönetici kayıtlarının takibi ve yönetimi
- Genel yönetim paneli (Dashboard)

### 🏢 2. Company Manager (`Areas/CompanyManager`)
- Şirket bilgilerini oluşturma ve güncelleme
- **Departman (`Department`)** ve **Unvan (`Title`)** tanımlama/düzenleme
- **Personel (`Employees`)** ekleme, güncelleme ve listeleme
- **İzin Türü (`LeaveType`)** ve **Harcama Türü (`ExpenseType`)** yapılandırma
- Personellerden gelen **İzin**, **Avans** ve **Harcama** taleplerinin detaylarını inceleme ve yönetme

### 👤 3. Personel (`Areas/Personel`)
- Şirket yöneticisi tarafından sisteme tanımlandıktan sonra kendi hesabıyla giriş yapma
- **İzin Talebi (`Leave`)**, **Avans Talebi (`Advance`)** ve **Harcama Talebi (`Expense`)** oluşturma, güncelleme ve durum takibi

---

## 🏗️ Mimari Yapı

Proje 4 ana katmandan oluşmaktadır:

```text
HumanResource.sln
├── HumanResource.Domain            # Varlıklar (Entities), Enum'lar ve temel soyutlamalar
├── HumanResource.Application       # İş mantığı (Services), AutoMapper, Autofac IoC, MailKit, ImageSharp
├── HumanResource.Infrastructure    # EF Core, SQL Server DbContext, Repository'ler, Bogus seed verileri
└── HumanRepository.Presentation    # ASP.NET Core MVC Web uygulaması (SiteAdmin, CompanyManager, Personel Areas)
```

---

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

| Kategori | Teknoloji / Paket |
| :--- | :--- |
| **Platform & Framework** | .NET 6.0, ASP.NET Core MVC |
| **Kimlik Doğrulama** | ASP.NET Core Identity (`Role` & `Area` bazlı yetkilendirme) |
| **Veri Erişimi & ORM** | Entity Framework Core 6.0, MS SQL Server |
| **IoC / DI Container** | Autofac (`Autofac.Extensions.DependencyInjection`) |
| **Nesne Eşleme** | AutoMapper |
| **E-Posta Servisi** | `NETCore.MailKit` |
| **Görsel İşleme** | `SixLabors.ImageSharp` |
| **Sayfalama** | `X.PagedList` & `X.PagedList.Mvc.Core` |
| **Örnek / Test Verisi** | `Bogus` |

---

## 🚀 Kurulum ve Çalıştırma

1. **Repoyu klonlayın:**
   ```bash
   git clone https://github.com/ahmetmanco/Human_Resource_Project.git
   cd Human_Resource_Project
   ```

2. **Veritabanı bağlantı dizesini yapılandırın:**
   `HumanRepository.Presentation/appsettings.json` dosyasındaki MS SQL Server bağlantı dizesini (`ConnectionStrings`) kendi yerel sunucunuza göre güncelleyin.

3. **Veritabanı migration işlemlerini uygulayın:**
   ```bash
   dotnet ef database update --project HumanResource.Infrastructure --startup-project HumanRepository.Presentation
   ```

4. **Uygulamayı çalıştırın:**
   ```bash
   dotnet run --project HumanRepository.Presentation
   ```

---

## 🤝 Katkı

Bu proje 3 kişilik bir yazılım geliştirme ekibi tarafından ortak çalışma ile geliştirilmiştir.
