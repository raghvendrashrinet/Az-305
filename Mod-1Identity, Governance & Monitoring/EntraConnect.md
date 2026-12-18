```
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    MICROSOFT ENTRA ID (Cloud)                                   │
│                                                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │  Entra ID (formerly Azure AD) — Cloud Identity & Access Management                      │   │
│   │  • User/group directory  • SSO to M365, Azure, SaaS apps  • Conditional Access          │   │
│   └─────────────────────────────────────────────────────────────────────────────────────────┘   │
│                              ▲  ▲  ▲                                                            │
│                              │  │  │                                                            │
│         ┌────────────────────┘  │  └──────────────────┐                                         │
│         │                       │                     │                                         │
│         │  PHS                  │  PTA                │  Federation (AD FS)                     │
│         │  (Password Hash Sync) │  (Pass-Through      │  (AD FS Token)                          │
│         │  • Hash of pw synced  │   Authentication)   │  • AD FS issues token                   │
│         │  • Cloud validates    │  • Agent forwards   │  • Smart cards, 3rd-party MFA           │
│         │    sign-in            │    to AD in real    │  • Existing AD FS infra                 │
│         │  • Simplest           │    time             │  • Most complex                         │
│         │                       │  • On-prem AD       │                                         │
│         │                       │    policies apply   │                                         │
│         │                       │    instantly        │                                         │
│         │                       │  • No hash stored   │                                         │
│         │                       │    in cloud         │                                         │
└─────────┼───────────────────────┼──────────────────── ┼─────────────────────────────────────────┘
          │                       │                     │
          │                       │                     │
          ▼                       ▼                     ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              ENTRA CONNECT (Bridge / Sync Layer)                                │
│                                                                                                 │
│   ┌─────────────────────────────────────────────┐  ┌────────────────────────────────────────┐   │
│   │   Entra Connect Sync (Traditional)          │  │   Entra Cloud Sync (Newer)             │   │
│   │   • Full-featured on-prem server            │  │   • Lightweight agent on domain member │   │
│   │   • Supports PHS + PTA + Federation         │  │   • Sync engine runs in the cloud      │   │
│   │   • ~30 min sync cycle                      │  │   • PHS only (no PTA/Federation)       │   │
│   │   • Heavier footprint                       │  │   • Microsoft's future direction       │   │
│   └─────────────────────────────────────────────┘  └────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
                               │
                               │  Syncs: users, groups, credentials, attributes
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                          ON-PREMISES ACTIVE DIRECTORY (AD DS)                                   │
│                                                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │  • Domain Controllers (AD DS)                                                           │   │
│   │  • PTA Agents (lightweight, optional)                                                   │   │
│   │  • AD FS Servers (optional, for federation)                                             │   │
│   └─────────────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

