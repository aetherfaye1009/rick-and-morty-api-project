# Contact List (Rick and Morty)

A Next.js (App Router) application that displays a list of contacts (characters) from the **Rick and Morty API**, with search, filters, pagination, and individual profile pages.

---

## 🚀 Features

- 🔍 Search by name and species  
- 🎯 Filter by gender and status  
- 📄 Server-side data fetching for initial load  
- 🔄 Client-side filtering with debounce  
- 📑 URL-synced filters (`?name=&status=&page=`)  
- 📊 Pagination with numbered pages  
- 👤 Individual profile page per contact  
- 🎬 Episode list per character  
- ♻️ Reusable components (DataTable, SearchField, DropdownField, Pagination)

---

## 📂 Project Structure

```bash
/app
  /contact
    page.js                     # Contacts list page (Server Component)

    /components
      ContactMain.js
      ContactToolbar.js  

    /[id]
      page.js                   # Individual contact page (Server Component)

      /components
        EpisodeList.js
        ProfileHeader.js
        ProfileInfo.js
        ProfileMain.js

/components
  /Input
    SearchField.js
    DropdownField.js

  /DataTable
    DataTable.js
    Pagination.js

/constants
  dropdownOptions.js
  tableHeaders.js

/lib
  contact.js                    # Utility functions related to contacts

/services
  contactService.js             # API layer (Rick and Morty API)

/styles
  typography.js
```
---

## 🧠 Architecture (How Data Flows)

### 1. API Layer (`/services/contactService.js`)
Responsible for:
- Calling Rick and Morty API  
- Handling fetch errors  
- Returning raw API data  

Functions:
- `fetchContactsFromAPI`
- `fetchSingleContactFromAPI`
- `fetchMultipleEpisodesFromAPI`

---

### 2. Normalizer Layer (`/lib/contact.js`)
Responsible for:
- Transforming raw API data into UI-friendly format  
- Formatting dates with `moment`  
- Flattening nested objects  
- Preparing pagination metadata  

Functions:
- `getContacts`
- `getSingleContact`

---

### 3. UI Layer (React Components)

#### Contacts List Page
- `ContactMain` (client component)
  - Manages search & filter state  
  - Syncs filters with URL  
  - Debounces API calls  
  - Renders:
    - `ContactToolbar`
    - `DataTable`

#### Individual Profile Page
- `ProfileMain` (client component)
  - Renders:
    - `ProfileHeader`
    - `ProfileInfo`
    - `EpisodeList` (uses `DataTable`)


---

## 🛠 Tech Stack

- **Next.js (App Router)**
- **React (Functional Components)**
- **Tailwind CSS**
- **Lodash (debounce)**
- **Moment.js**
- **Rick and Morty API**

---

## ▶️ Running the Project

```bash
npm install
npm run dev
```
- Then open : http://localhost:3000/contact