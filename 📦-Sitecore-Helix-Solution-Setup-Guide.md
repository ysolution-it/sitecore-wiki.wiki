
# 📦 Sitecore Helix Solution Setup Guide

This guide outlines the steps to create a new Sitecore solution using the [Helix architecture pattern](https://helix.sitecore.net/), focusing on structure, naming conventions, and configuration tips.

---

## ✅ Prerequisites

- Visual Studio (any version supporting .NET Framework as per your Sitecore version)
- Sitecore installed (locally or on a shared dev instance)
- Git or preferred source control (optional)

---

## 🛠 Steps to Create the Solution

### 1. Create a Blank Solution

- Open Visual Studio.
- Create a new **Blank Solution**.
- Name it following your project naming conventions (e.g., `Ysolution-Portal-Backend.sln`).

---

### 2. Create a New Project

- Add a new project to the solution:
  - Type: **Empty ASP.NET Web Application** (not MVC).
  - Name: Follow the Helix pattern:
    ```
    SiteCore.Ysolution.Portal
    └── src
        └── Project
            └── Website
    ```

---

## 🧱 Project Structure (Helix-Based)

Here's the folder hierarchy to follow:

```
Root
│
└── src
    ├── Foundation
    │   └── (Modules here)
    ├── Feature
    │   └── (Modules here)
    └── Project
        └── Website
```

> 📌 Tip: The layers (`Foundation`, `Feature`, `Project`) and modules should be created as needed based on business logic and functionalities.

---

## 📝 Notes

- Each module should follow its layer's naming convention.
- Keep modules modular and loosely coupled.
- Use the same namespace conventions as the folder structure.

---

## ⚙️ Configuration

### Web.config Setting

After adding the `web.config` file:

- Set **Build Action** to `None`:
  - Right-click `web.config` → Properties → `Build Action` → **None**

> This prevents it from being compiled or causing web application conflicts during builds.

---

## 📂 Example Project Path

```
ysolution-portal-backend\
└── SiteCore.Ysolution.Portal\
    └── src\
        └── Project\
            └── Website\
```

---

## 📚 Next Steps

- Add `Feature`, `Foundation`, and additional `Project` layer modules.
- Set up Sitecore serialization (e.g., with Sitecore CLI or TDS).
- Define roles for deployment, templates, and item structure based on the solution goals.
