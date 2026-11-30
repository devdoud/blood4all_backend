<div align="center">

# 🩸 Blood4All — API (V1, 2023)

**API du prototype Blood4All : la recherche de sang dans les banques de sang les plus proches, pour les médecins.**

![Next.js](https://img.shields.io/badge/Next.js_API-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</div>

> ℹ️ C'était mon **projet de fin de formation**. Une **V2 complète** (NestJS + Flutter, sécurisée et testée) est disponible ici : **[blood4all_new_version](https://github.com/devdoud/blood4all_new_version)**.

## 🎯 Le concept

Blood4All aide les médecins à trouver rapidement une poche de sang compatible :

- 🔎 **Recherche** selon le groupe sanguin, le facteur rhésus, le poids du patient et la quantité souhaitée (en ml), avec des alternatives si rien n'est disponible
- 🗓️ **Réservation** de la poche avec génération d'un **QR code**, partagé avec la famille du patient et présenté à la banque de sang pour le retrait
- 🏥 **Côté banque de sang** : consultation des stocks par groupe et rhésus, et mise à jour après chaque retrait

**Pistes d'évolution** identifiées à l'époque : carte des banques de sang proches (horaires, besoins, itinéraire), rappels de don, campagnes de sensibilisation, partage sur les réseaux sociaux.

## 🧱 Stack technique

Next.js (routes API) · Prisma · PostgreSQL · JWT · bcrypt · Nodemailer · génération de QR codes · SMS (Vonage, MessageBird)

## 🚀 Installation

```bash
git clone https://github.com/devdoud/blood4all_backend.git
cd blood4all_backend
npm install
cp .env.example .env     # puis renseigne DATABASE_URL
npx prisma migrate dev
npm run dev
```

## 📖 Référence de l'API

## 👨‍⚕️ Doctor

## Signup 
```
https://blood4all-backend.vercel.app/api/auth/doctor/signup
```
### Credentials
```
{
  "firstname": "Ayinde",
  "lastname": "Olagoke",
  "email": "adeyemi@gmail.com",
  "telephone": "0022996173296",
  "password": "password",
  "numOrdreNational": "NUM/0000/ONMB/DEP/AAAA",
  "hopital": "CNHU"
}
```
### result 
```
{
  "user": {
    "id": "clj5m9sww0000mo08tojglpa5",
    "createdAt": "2023-06-21T11:14:10.195Z",
    "updatedAt": "2023-06-21T11:14:10.195Z",
    "firstname": "Adeyemi",
    "lastname": "Olagoke",
    "email": "adeyemi@gmail.com",
    "telephone": "0022996173296",
    "password": "$2b$10$MEnA7hEGWYA2NKFam1SgDeLAWJ1GrmxNVYdWCV4T2aGnDhrXFm/HO",
    "profil": null,
    "hopital": "CNHU",
    "numOrdreNational": "NUM/0000/ONMB/DEP/AAAA"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImNsajVtOXN3dzAwMDBtbzA4dG9qZ2xwYTUiLCJlbWFpbCI6ImFkZXllbWlAZ21haWwuY29tIiwiaWF0IjoxNjg3MzYzOTE5LCJleHAiOjE2ODczNjc1MTl9.DVH-DH9H6K5V9jzQM2skRwD8nPwk4agezRKEIb4iBq0"
}
```
## SignIn
```
https://blood4all-backend.vercel.app/api/auth/doctor/signin
```
### credential
```
{
  "email": "alade@gmail.com",
  "password": "tete"
}
```
### result
```
{
  "user": {
    "id": "clj5xye650000ml08m68lofnp",
    "createdAt": "2023-06-21T16:41:13.196Z",
    "updatedAt": "2023-06-21T16:41:13.196Z",
    "firstname": "Alade",
    "lastname": "Oyinbo",
    "email": "alade@gmail.com",
    "telephone": "0022996173296",
    "password": "$2b$10$pzQNkYPv1WV7Fk4KEJILYuoshwCWevDtjxAbn3L0yuycGjffgW0Q6",
    "profil": null,
    "hopital": "HOMEL",
    "numOrdreNational": "NUM/0000/ONMB/DEP/AAAA"
  }
}
```

## Logout
```
```
### credential
### result

## Get all doctors
```
https://blood4all-backend.vercel.app/api/doctor
```

### result
```
{
  "doctor": [
    {
      "id": "clj5m9sww0000mo08tojglpa5",
      "createdAt": "2023-06-21T11:14:10.195Z",
      "updatedAt": "2023-06-21T11:14:10.195Z",
      "firstname": "Adeyemi",
      "lastname": "Olagoke",
      "email": "adeyemi@gmail.com",
      "telephone": "0022996173296",
      "password": "$2b$10$MEnA7hEGWYA2NKFam1SgDeLAWJ1GrmxNVYdWCV4T2aGnDhrXFm/HO",
      "profil": null,
      "hopital": "CNHU",
      "numOrdreNational": "NUM/0000/ONMB/DEP/AAAA"
    },
    {
      "id": "clj5xye650000ml08m68lofnp",
      "createdAt": "2023-06-21T16:41:13.196Z",
      "updatedAt": "2023-06-21T16:41:13.196Z",
      "firstname": "Alade",
      "lastname": "Oyinbo",
      "email": "alade@gmail.com",
      "telephone": "0022996173296",
      "password": "$2b$10$pzQNkYPv1WV7Fk4KEJILYuoshwCWevDtjxAbn3L0yuycGjffgW0Q6",
      "profil": null,
      "hopital": "HOMEL",
      "numOrdreNational": "NUM/0000/ONMB/DEP/AAAA"
    }
  ]
}
```

## Get a specific doctor by id
```
https://blood4all-backend.vercel.app/api/doctor/clj5m9sww0000mo08tojglpa5
```
### credential
```
id = clj5m9sww0000mo08tojglpa5
```
### result

## POST for search
```
https://blood4all-backend.vercel.app/api/doctor/clj5m9sww0000mo08tojglpa5
```

### credential
```
{
  "groupeSanguin": "O+",
  "nombrePoches": 2,
  "productType": "globule rouge"
}
```

### result
```
[
  [
    "CNHU-HKM",
    "Cotonou en face de la presidence.",
    2
  ]
]
```

## Get All Doctors
```
https://blood4all-backend.vercel.app/api/doctor
```
### credential
```
None
```
### results
```
{
  "doctor": [
    {
      "id": "clj5m9sww0000mo08tojglpa5",
      "createdAt": "2023-06-21T11:14:10.195Z",
      "updatedAt": "2023-06-21T11:14:10.195Z",
      "firstname": "Adeyemi",
      "lastname": "Olagoke",
      "email": "adeyemi@gmail.com",
      "telephone": "0022996173296",
      "password": "$2b$10$MEnA7hEGWYA2NKFam1SgDeLAWJ1GrmxNVYdWCV4T2aGnDhrXFm/HO",
      "profil": null,
      "hopital": "CNHU",
      "numOrdreNational": "NUM/0000/ONMB/DEP/AAAA"
    },
    {
      "id": "clj5xye650000ml08m68lofnp",
      "createdAt": "2023-06-21T16:41:13.196Z",
      "updatedAt": "2023-06-21T16:41:13.196Z",
      "firstname": "Alade",
      "lastname": "Oyinbo",
      "email": "alade@gmail.com",
      "telephone": "0022996173296",
      "password": "$2b$10$pzQNkYPv1WV7Fk4KEJILYuoshwCWevDtjxAbn3L0yuycGjffgW0Q6",
      "profil": null,
      "hopital": "HOMEL",
      "numOrdreNational": "NUM/0000/ONMB/DEP/AAAA"
    },
    {
      "id": "clj6xupzd0000mk08cbi8hnou",
      "createdAt": "2023-06-22T09:26:08.125Z",
      "updatedAt": "2023-06-22T09:26:08.125Z",
      "firstname": "HONVO",
      "lastname": "Epiphane",
      "email": "honvo@gmail.com",
      "telephone": "0022966154804",
      "password": "$2b$10$Z1EhJM5kFdtd9uwKd2BYquGG50JUPUR8YAkmpf8JBO50rTrYCV2Di",
      "profil": null,
      "hopital": "Porto-Novo National Hospital",
      "numOrdreNational": "NUM/0000/ONMB/DEP/AAAA"
    }
  ]
}
```

## Generate QRcode
```
https://blood4all-backend.vercel.app/api/doctor/reservation
```

# BloodBank

## Signup
```
https://blood4all-backend.vercel.app/api/auth/bloodbank/signup
```

### credential
```
{
  "name": "hopitalf Calavi",
  "addresse": "aconville",
  "email": "calavicontact@gmail.com",
  "telephone": "0022924000000",
  "password": "pass"
}
```

### result
```
{
  "bank": {
    "id": "clja4gcvg0000mi09me9jqivx",
    "createdAt": "2023-06-24T14:54:13.791Z",
    "updatedAt": "2023-06-24T14:54:13.791Z",
    "nameBankBlood": "hopitalf Calavi",
    "adresse": "aconville",
    "email": "calavicontact@gmail.com",
    "password": "$2b$10$zyDSvdi55S02UAYzLYUonuUmoP0U20hBwvoadJ/OHRuVaEhE01ZM2",
    "telephone": "0022924000000",
    "longitude": null,
    "lagitude": null
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImNsamE0Z2N2ZzAwMDBtaTA5bWU5anFpdngiLCJuYW1lQmFua0Jsb29kIjoiaG9waXRhbGYgQ2FsYXZpIiwiaWF0IjoxNjg3NjE4NDU0LCJleHAiOjE2ODc2MjIwNTR9.ByaLkJvq6SRcZtXTxEDygsFvq4cQuVnrE5LuSnCuioM"
}
```

## Signin
```
https://blood4all-backend.vercel.app/api/auth/bloodbank/signin
```

### credential
```
{
  "email": "contacthsakete@exemple.com",
  "password": "passhome"
}
```
### results
```
{
  "user": {
    "id": "clja7h2ho0000l908l665mwec",
    "createdAt": "2023-06-24T16:18:45.839Z",
    "updatedAt": "2023-06-24T16:18:45.839Z",
    "nameBankBlood": "hopital de zone Sakete",
    "adresse": "Non loin du cimetiere musulman",
    "email": "contacthsakete@exemple.com",
    "password": "$2b$10$BwQVSOfd4/i.megyAfg83eDq8DSnOxsZtsU.BwHalFlREA.HLX3xK",
    "telephone": "0022924000000",
    "longitude": null,
    "lagitude": null
  }
}
```
## Get all BloodBank


## Get a specific BloodBank by Id

## Create Blood

## Delete a specific Blood

## Update a specific Blood

## Get all Blood for a specific BloodBank


# Users

## Signup
```
https://blood4all-backend.vercel.app/api/auth/User/signup
```
### credential
```
{
  "firstName": "ADECHIAN",
  "lastName": "Aichath",
  "phoneNumber": "0022990010001",
  "email": "aichatadechian@gmail.com",
  "password": "exempass20"
}
```
### result
```
{
  "user": {
    "id": "cljaafjbg0000i6089ju269iq",
    "createdAt": "2023-06-24T17:41:33.109Z",
    "updatedAt": "2023-06-24T17:41:33.109Z",
    "firstname": "ADECHIAN",
    "lastname": "Aichath",
    "email": "aichatadechian@gmail.com",
    "telephone": "0022990010001",
    "password": "exempass20",
    "profil": null
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImNsamFhZmpiZzAwMDBpNjA4OWp1MjY5aXEiLCJlbWFpbCI6ImFpY2hhdGFkZWNoaWFuQGdtYWlsLmNvbSIsImlhdCI6MTY4NzYyODQ5MywiZXhwIjoxNjg3NjMyMDkzfQ.7JhfrGQIniRQdniZVHZpVpqn5DokJ1Xd1plchz8NIIo"
}
```

## Signin
```

```
### credentials
```
```
### result
```
```

## Get all users

