**English** | [Türkçe](README.tr.md)

<p align="center">
  <img src="docs/assets/banner.png" alt="Task tracking: a layered task tracking web app, built for a software engineering course." width="100%">
</p>

<p align="center">
  <img alt="Learning archive" src="https://img.shields.io/badge/status-learning%20archive-2f5bd3?labelColor=1f2937">
  <img alt=".NET 5" src="https://img.shields.io/badge/.NET-5-2f5bd3?labelColor=1f2937&logo=dotnet&logoColor=white">
  <img alt="2022" src="https://img.shields.io/badge/year-2022-2f5bd3?labelColor=1f2937">
</p>

# Task tracking

> **Learning archive.** I wrote this while learning, in 2022. It is kept as a record and is read-only: not maintained and not meant for production use.

A task tracking web app built for a university software engineering course in March 2022. An admin assigns tasks with an urgency level to members, members write reports on their tasks, and both sides get notifications. Reports can be exported to Excel and PDF. The code and the user interface are in Turkish.

## Structure

```mermaid
flowchart TB
    web[Web<br>Admin and Member areas] --> biz[Business]
    web --> dto[DTO]
    biz --> dal[DataAccess<br>EF Core, SQL Server]
    dal --> ent[Entities]
```

## What's inside

| Project | Role |
|---|---|
| `CahitYazilim.Todo.Entities` | `Gorev` (task), `Aciliyet` (urgency), `Rapor` (report), `Bildirim` (notification), Identity users and roles |
| `CahitYazilim.Todo.DataAccess` | EF Core and ASP.NET Core Identity on SQL Server |
| `CahitYazilim.Todo.Business` | Services and FluentValidation rules |
| `CahitYazilim.Todo.DTO` | Data transfer objects, mapped with AutoMapper |
| `CahitYazilim.Todo.Web` | ASP.NET Core MVC with `Admin` and `Member` areas, Excel (EPPlus) and PDF (iTextSharp) export |
| `Yazilim_Muhendisligi_Proje` | The course project skeleton |

Course presentation: [YAZILIM MÜHENDİSLİĞİ PROJE.pptx](https://github.com/cahitarslan/IsTakipProjesi/files/8190648/YAZILIM.MUHENDISLIGI.PROJE.pptx)

## Running it

Needs SQL Server; set the connection string and run `CahitYazilim.Todo.Web` (.NET 5, out of support).

## Where my work is now

This repository is a snapshot of how I learned, not how I build today. For current work see [payment-core](https://github.com/cahitarslan/payment-core), [aldanma](https://github.com/cahitarslan/aldanma), [evrakci](https://github.com/cahitarslan/evrakci) and [cahitarslan.com](https://cahitarslan.com).
