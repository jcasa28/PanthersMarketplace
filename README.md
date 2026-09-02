# Panthers Marketplace 🐆💲🎓

Panthers Marketplace is an iOS marketplace built exclusively for Florida International University (FIU) students.

The platform allows students to buy and sell used items within the FIU community, helping students save money by purchasing second-hand products while giving other students an easy way to earn money from items they no longer need.

Unlike general-purpose marketplaces, Panthers Marketplace is designed around a university-verified community. User registration is restricted to valid FIU email addresses, helping keep the marketplace limited to FIU students.

### Purpose

College students frequently need textbooks, electronics, furniture, clothing, school supplies, and other items while trying to keep expenses low.

At the same time, students often own items they no longer use that could be useful to someone else on campus.

Panthers Marketplace connects these two groups:

* Buyers can find affordable second-hand products from other FIU students.
* Sellers can earn money by listing items they no longer need.
* Students interact within a marketplace designed specifically for their university community.

The goal is to create a more affordable and convenient way for students to exchange goods while promoting reuse within the FIU community.


### Tech Stack

**iOS**

* Swift
* SwiftUI
* Xcode
* MVVM architecture

**Backend**

* Supabase
* PostgreSQL
* Supabase Authentication
* Supabase Swift SDK

**Testing**

* XCTest
* XCUITest


### System Architecture
```
┌─────────────────────────────────┐
│          iOS Application        │
│                                 │
│       Swift + SwiftUI           │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│           ViewModels            │
│                                 │
│   Authentication                │
│   Profiles                      │
│   Marketplace Logic             │
└────────────────┬────────────────┘
                 │
                 │ Supabase Swift SDK
                 ▼
┌─────────────────────────────────┐
│            Supabase             │
│                                 │
│   Authentication                │
│   PostgreSQL Database           │
│   Backend Services              │
└─────────────────────────────────┘
```

SwiftUI handles the user interface while ViewModels manage application state and communication with the Supabase backend.



#### Key Features

FIU-Only Registration

Panthers Marketplace is designed as a closed marketplace for the FIU community.

Authentication is handled through Supabase, and account registration is restricted to users with an authorized FIU email address.
```
User Registration
       │
       ▼
Enter FIU Email
       │
       ▼
Email Validation
       │
   ┌───┴────┐
   │        │
 Valid    Invalid
   │        │
   ▼        ▼
Create    Reject
Account   Registration

```

This prevents users outside the FIU community from creating regular marketplace accounts.



### Student Marketplace

Students can use the platform to buy and sell second-hand goods within their university community.

Typical marketplace categories can include:

* Textbooks
* Electronics
* Furniture
* Clothing
* School supplies
* Dorm and apartment items
* Other student essentials

### User Profiles
Authenticated students have profiles connected to their marketplace activity.


**Backend Data Persistence**

Application data is stored using Supabase’s PostgreSQL database and accessed by the iOS application through the Supabase Swift SDK.


### Authentication Flow

        Panthers Marketplace
                 │
                 ▼
          Sign Up / Login
                 │
                 ▼
        Supabase Authentication
                 │
                 ▼
        FIU Email Validation
                 │
          ┌──────┴──────┐
          │             │
      Authorized     Unauthorized
          │             │
          ▼             ▼
      User Account     Access
        Created        Denied
          │
          ▼
      Marketplace

Restricting registration to FIU users helps create a more relevant and university-focused marketplace.



## Project Structure
```
PanthersMarketplace/
│
├── Panthers Marketplace/
│   └── Main iOS application
│
├── Panthers Marketplace.xcodeproj/
│   └── Xcode project configuration
│
├── Panthers MarketplaceTests/
│   └── Unit tests
│
├── Panthers MarketplaceUITests/
│   └── UI tests
│
├── supabase/
│   ├── Environment.swift
│   ├── SupabaseConfig.swift
│   └── config.toml
│
├── AuthViewModel.swift
├── ProfileView.swift
├── ProfileViewModel.swift
└── README.md
```


### Environment Configuration

The application requires a Supabase project.

Configure the following environment variables:

SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_PROJECT_REF=your_project_reference

Sensitive backend credentials should never be committed directly to the repository.



### Running the Application

Requirements

* macOS
* Xcode
* Swift
* iOS Simulator or physical iOS device
* Supabase project

Clone the repository:
```
git clone https://github.com/jcasa28/PanthersMarketplace.git
```
Enter the project:
```
cd PanthersMarketplace
```
Open it in Xcode

Configure the Supabase environment variables, select an iOS simulator or physical device, and run the application through Xcode.


### Security

Panthers Marketplace uses Supabase Authentication for identity management.

Important security considerations include:

* FIU email restriction during registration
* Authenticated access to marketplace functionality
* Supabase Row Level Security (RLS) policies
* Client access through the Supabase anonymous key
* No service_role or administrative credentials stored in the iOS application
* Environment-based backend configuration



### Testing

The project includes separate testing targets for unit and UI testing:
```
Panthers MarketplaceTests/
Panthers MarketplaceUITests/
```
Tests can be executed through Xcode using:
```
Product → Test
```
or:
```
⌘ + U
```



**Built With**

Swift · SwiftUI · Supabase · PostgreSQL · Xcode
