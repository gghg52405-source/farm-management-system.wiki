# Authentication and API Routes

ឯកសារនេះសង្ខេបអំពីលំហូរផ្ទៀងផ្ទាត់អត្តសញ្ញាណ (authentication), ការការពារ API routes, audit logs និងការគ្រប់គ្រង state នៅលើ branch `feat/frontend-init`។

## Token Flow & Route Protection
- `backend/src/server.js` វាយតម្លៃ `req.admin` និងការពារ `/api/*` routes ដោយបំបែកទិន្នន័យតាម `admin_id`
- `farms.js`, `plots.js`, `crops.js`, `inputs.js` និង `activities.js` ត្រង queries និង mutations តាម `req.admin.id`
- ការហៅ `PUT` / `DELETE` លើ record ID របស់គណនីផ្សេង ត្រូវត្រឡប់ `404` ដើម្បីការពារការលេចធ្លាយ ID

## Audit Logs
- `GET /api/auth/logs` ត្រឡប់មកតែ `admin_audit_logs` ដែលជារបស់គណនី Admin កំពុងចូលប្រើប៉ុណ្ណោះ
- កត់ត្រាព្រឹត្តិការណ៍សំខាន់ៗ (login, logout និងការកែប្រែទិន្នន័យ) ដើម្បីងាយស្រួល audit

## Frontend State Hygiene & Dev Proxy
- **Logout reset:** ពេលចាកចេញ (logout) ត្រូវសម្អាត auth state និង reset summary cards ព្រមទាំង tables (`farms`, `plots`, `crops`, `inputs`, `activities`) ទៅ `0` ឬទទេ
- **Dev proxy:** `frontend/vite.config.js` បញ្ជូន API requests ទៅកាន់ backend (`node backend/src/server.js`)
- **Reload persistence:** បន្ទាប់ពី restart backend និង reload ទំព័រ ទិន្នន័យ និង audit logs របស់គណនីនីមួយៗត្រូវរក្សាភាពត្រឹមត្រូវដដែល
