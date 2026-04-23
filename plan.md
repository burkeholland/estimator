# Vehicle Repair Estimate PWA — PRD

## Problem Statement

Auto professionals (mechanics, shop owners, service writers) spend significant time manually looking up repair costs across multiple sources when giving estimates. A mechanic needs to answer: *"What will it cost to replace the water pump on a 2022 Lincoln Aviator?"* Currently they must:
1. Look up the vehicle specs
2. Find the labor hours (often from flat-rate manuals)
3. Look up part prices
4. Calculate labor × hourly rate
5. Present a breakdown to the customer

This is slow, error-prone, and creates friction in the estimate process.

---

## Solution

A **Progressive Web App (PWA)** called **"Estimator"** that lets users:
1. Enter a vehicle repair request in **natural language** (e.g., "2022 Lincoln Aviator replace water pump")
2. Have **AI parse** the query to extract: Year, Make, Model, Repair Operation
3. Receive an **itemized estimate** (parts + labor breakdown) from the VehicleDatabases.com Repair Pricing API
4. **Configure** their own labor rate
5. **Export** the estimate as a PDF to share with the customer
6. **Cloud-sync** estimates across devices via Firebase

---

## User Stories

### Search & Estimation
1. As a mechanic, I want to **enter a natural language query** like "2022 Lincoln Aviator replace water pump" so that I don't have to manually look up vehicle specs and labor times.
2. As a mechanic, I want the app to **intelligently parse** my query and extract Year, Make, Model, and Repair Operation, so I can get an estimate with minimal input.
3. As a mechanic, I want to **see a full cost breakdown** (parts cost, labor hours × rate, total) so I can explain the estimate to my customer.
4. As a mechanic, I want the app to **tell me when it can't parse** my query, so I know to rephrase or provide more details.
5. As a mechanic, I want to **override or correct** parsed values (year, make, model, repair) before submitting, in case the AI got something wrong.

### Configuration
6. As a mechanic, I want to **set my own labor rate** ($/hour) so estimates reflect my actual shop pricing.
7. As a mechanic, I want my labor rate to **persist across sessions** (cloud sync), so I don't have to re-enter it.

### Estimate Management
8. As a mechanic, I want to **save estimates to the cloud**, so I can access them from any device.
9. As a mechanic, I want to **view past estimates**, so I can reference previous work for the same vehicle or repair.
10. As a mechanic, I want to **delete old estimates**, to keep my list manageable.
11. As a mechanic, I want to **search my past estimates** by vehicle or repair type, so I can find quickly find relevant history.

### Export
12. As a mechanic, I want to **export an estimate as a PDF**, so I can email or print it for the customer.
13. As a mechanic, I want the PDF to look **professional** (formatted cleanly with logo placeholder, shop name, date), so it builds customer trust.
14. As a mechanic, I want to **share the PDF via iOS share sheet** (or Android share), so I can send it however the customer prefers.

### PWA / Offline
15. As a mechanic, I want to **install the app on my iPhone home screen**, so it behaves like a native app.
16. As a mechanic, I want the app to **work offline** (at least for viewing saved estimates), so I can access data in the shop basement with no signal.
17. As a mechanic, I want the app to **load instantly** (fast performance), so I'm not waiting around during a busy workday.

### Error Handling
18. As a mechanic, I want **clear error messages** when the API fails, so I'm not left wondering why no estimate appeared.
19. As a mechanic, I want to **retry failed requests**, so I can recover from transient errors.

---

## Implementation Decisions

### Tech Stack
- **Framework**: Next.js 14+ (App Router) — fastest React framework with SSR and API routes
- **Language**: TypeScript — type safety, less runtime errors
- **Styling**: Tailwind CSS — rapid UI development
- **AI/NLP Parsing**: OpenAI GPT-4o-mini API — extract year, make, model, repair operation from natural language. Fast, cheap, reliable.
- **Backend API**: Next.js API Routes — serverless functions to call VehicleDatabases.com securely (API key hidden server-side)
- **Database/Auth**: Firebase — Firestore for estimate storage, Firebase Auth for simple email login
- **PDF Generation**: @react-pdf/renderer — generate professional PDFs client-side
- **PWA**: next-pwa — service worker, manifest, installable on home screen
- **Deployment**: Vercel — native Next.js support, fast global CDN

### Module Architecture

#### 1. `EstimateParser` (Deep Module)
- **Interface**: `parseNaturalLanguageQuery(query: string) → ParsedEstimateRequest`
- **Input**: "2022 Lincoln Aviator replace water pump"
- **Output**: `{ year: "2022", make: "Lincoln", model: "Aviator", repairOperation: "Replace water pump", confidence: 0.95 }`
- **Error output**: `{ error: "Could not parse query", missingFields: ["year", "model"] }`
- **Implementation**: OpenAI GPT-4o-mini with structured output (JSON mode)
- **Testing**: Unit tests with various query formats (vague, misspelled, partial info)

#### 2. `RepairEstimateAPI` (Deep Module)
- **Interface**: `getRepairEstimate(parsed: ParsedEstimateRequest) → RepairEstimate`
- **Input**: `{ year, make, model, repairOperation }`
- **Output**: `{ operation, partsCost: { low, high }, laborHours, totalEstimate: { low, high } }`
- **Error handling**: timeout → retry once, then return user-friendly error
- **Caching**: Cache successful responses in Firestore for 24h to reduce API calls
- **Testing**: Mock API responses, test error handling

#### 3. `EstimateStore` (Firebase Module)
- **Interface**: CRUD operations on estimates + user preferences (labor rate)
- **Firestore schema**: `estimates/{estimateId}` with fields: vehicleInfo, repairOperation, partsCost, laborHours, laborRate, totalCost, createdAt, userId
- **Security rules**: Users can only read/write their own estimates
- **Testing**: Firebase Emulator Suite for local testing

#### 4. `PDFExporter` (Module)
- **Interface**: `generateEstimatePDF(estimate: RepairEstimate, shopInfo: ShopInfo) → Blob`
- **Output**: Professional PDF with vehicle info, repair, itemized costs, date, shop name placeholder
- **Testing**: Snapshot test PDF output structure

#### 5. `LaborRateConfig` (Module)
- **Interface**: `getLaborRate(userId) / setLaborRate(userId, rate)`
- **Persisted in**: Firestore `userPreferences/{userId}`
- **Default**: $100/hr if not set

### API Design

#### Internal API Routes (Next.js)

**POST /api/estimate/parse**
- Calls OpenAI to parse natural language
- Request: `{ query: string }`
- Response: `{ year?, make?, model?, repairOperation?, confidence?, error? }`

**POST /api/estimate/lookup**
- Calls VehicleDatabases.com Repair Pricing API (server-side, key hidden)
- Request: `{ year, make, model, repairOperation }`
- Response: `{ operation, parts, labor, totalCost }`
- Caches in Firestore for 24h

**GET /api/estimates**
- Lists user's saved estimates from Firestore
- Auth: Firebase token required

**POST /api/estimates**
- Saves estimate to Firestore
- Auth: Firebase token required

**DELETE /api/estimates/[id]**
- Deletes estimate from Firestore
- Auth: Firebase token required

### PWA Configuration
- **Service Worker**: Cache static assets + stale-while-revalidate for API responses
- **Manifest**: Installable, standalone display mode, app icon
- **Offline**: Show cached estimates when offline, queue API calls for when online
- **iOS splash screen**: Proper meta tags for PWA install prompt

### Firebase Setup
- **Auth**: Email/password (simple, no OAuth needed for personal use)
- **Firestore**: Estimates collection + UserPreferences collection
- **Security Rules**:
  ```
  match /estimates/{estimateId} {
    allow read, write: if request.auth != null && request.auth.uid == resource.data.userId;
  }
  match /userPreferences/{userId} {
    allow read, write: if request.auth != null && request.auth.uid == userId;
  }
  ```

---

## Testing Decisions

### What Makes a Good Test
- Test **external behavior only** — do not test internal implementation details
- Mock all external dependencies (OpenAI, VehicleDatabases API, Firebase)
- Tests should pass regardless of how the module is implemented internally

### Modules to Test

1. **`EstimateParser`** — Critical module, must have high test coverage
   - Test: Various natural language inputs → expected parsed output
   - Test: Vague query → error response with missing fields
   - Test: Invalid vehicle → appropriate error
   - Test: Confidence threshold handling

2. **`RepairEstimateAPI`** (API route handler)
   - Test: Successful API call → correct response structure
   - Test: API failure → retry once, then error
   - Test: Invalid inputs → 400 with helpful error

3. **Firebase Security Rules**
   - Test: User can only access their own estimates
   - Test: Unauthenticated requests are denied

4. **PDF Output**
   - Test: Generated PDF contains required fields (vehicle, repair, costs, date)
   - Test: PDF is valid and non-empty

### Prior Art
- Next.js API route testing with `msw` (Mock Service Worker)
- Firestore testing with Firebase Emulator Suite
- React component testing with `@testing-library/react`

---

## Out of Scope

- **Native iOS/Android apps** — PWA only for v1
- **Multi-user/shop collaboration** — Single-user for personal use
- **Payment processing** — Estimates only, no transactions
- **Appointment scheduling** — Out of scope
- **Real-time chat or messaging** — Out of scope
- **Inventory management / parts ordering** — Out of scope
- **Integration with accounting software** — Out of scope
- **SMS or email notifications** — Out of scope
- **AI-powered diagnosis** (symptoms → likely repair) — v2 maybe
- **Barcode/VIN scanning** — Manual text entry only for v1

---

## Further Notes

### Why Next.js over plain React + Vite?
- API routes built-in (no separate Express/NestJS server needed)
- SSR for fast initial page loads
- Vercel deployment is free for personal use
- File-based routing reduces boilerplate

### Why client-side PDF generation?
- Reduces server costs (no PDF rendering server needed)
- Works offline
- Faster for the user

### Why GPT-4o-mini over fine-tuned model or regex?
- Handles misspellings, partial info, varied phrasing
- Can ask clarifying questions via error responses
- Cheap ($0.15/1M tokens input) — negligible cost at personal use scale

### VehicleDatabases.com API Limits
- Free tier: 10 calls/month (good for development testing)
- Paid tiers: $14.99/mo (1,200 calls), $99.90/mo (10,000 calls)
- Cache responses in Firestore for 24h to minimize calls

### Security
- VehicleDatabases.com API key stored in `.env`, never exposed to client
- Firebase Auth prevents unauthorized access
- All API routes validate Firebase token server-side
