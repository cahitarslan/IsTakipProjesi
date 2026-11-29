[English](README.md) | **Türkçe**

<p align="center">
  <img src="docs/assets/banner.tr.png" alt="İş takip: yazılım mühendisliği dersi için yapılmış katmanlı bir iş takip web uygulaması." width="100%">
</p>

<p align="center">
  <img alt="Öğrenme arşivi" src="https://img.shields.io/badge/durum-%C3%B6%C4%9Frenme%20ar%C5%9Fivi-2f5bd3?labelColor=1f2937">
  <img alt=".NET 5" src="https://img.shields.io/badge/.NET-5-2f5bd3?labelColor=1f2937&logo=dotnet&logoColor=white">
  <img alt="2022" src="https://img.shields.io/badge/y%C4%B1l-2022-2f5bd3?labelColor=1f2937">
</p>

# İş takip

> **Öğrenme arşivi.** Bunu 2022 yılında öğrenirken yazdım. Kayıt olarak duruyor ve salt okunur: bakımı yapılmıyor, üretimde kullanmak için değil.

Mart 2022'de bir üniversite yazılım mühendisliği dersi için yapılmış iş takip web uygulaması. Yönetici üyelere aciliyet derecesiyle görev atıyor, üyeler görevleri için rapor yazıyor, iki taraf da bildirim alıyor. Raporlar Excel ve PDF'e aktarılabiliyor.

## Yapı

```mermaid
flowchart TB
    web[Web<br>Admin and Member areas] --> biz[Business]
    web --> dto[DTO]
    biz --> dal[DataAccess<br>EF Core, SQL Server]
    dal --> ent[Entities]
```

## İçinde ne var

| Proje | Görevi |
|---|---|
| `CahitYazilim.Todo.Entities` | `Gorev`, `Aciliyet`, `Rapor`, `Bildirim`, Identity kullanıcı ve rolleri |
| `CahitYazilim.Todo.DataAccess` | SQL Server üzerinde EF Core ve ASP.NET Core Identity |
| `CahitYazilim.Todo.Business` | Servisler ve FluentValidation kuralları |
| `CahitYazilim.Todo.DTO` | AutoMapper ile eşlenen veri transfer nesneleri |
| `CahitYazilim.Todo.Web` | `Admin` ve `Member` alanlı ASP.NET Core MVC, Excel (EPPlus) ve PDF (iTextSharp) çıktısı |
| `Yazilim_Muhendisligi_Proje` | Ders projesinin iskeleti |

Ders sunumu: [YAZILIM MÜHENDİSLİĞİ PROJE.pptx](https://github.com/cahitarslan/IsTakipProjesi/files/8190648/YAZILIM.MUHENDISLIGI.PROJE.pptx)

## Çalıştırmak

SQL Server gerekiyor; bağlantı cümlesini ayarlayıp `CahitYazilim.Todo.Web` projesini çalıştır (.NET 5, desteği bitmiş).

## Bugünkü işlerim

Bu repo nasıl öğrendiğimin bir kaydı, bugün nasıl yazdığımın değil. Güncel işler için [payment-core](https://github.com/cahitarslan/payment-core), [aldanma](https://github.com/cahitarslan/aldanma), [evrakci](https://github.com/cahitarslan/evrakci) ve [cahitarslan.com](https://cahitarslan.com).
