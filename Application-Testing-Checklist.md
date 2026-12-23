# Application Testing Checklist

បញ្ជីផ្ទៀងផ្ទាត់មុនបិទ Issue #6 និងមុនបង្កើត Pull Request ពី `feat/frontend-init` ចូល `main`។

## 1. Clean Repo Check
- [ ] ពិនិត្យ `git status -s` នៅលើ branch `feat/frontend-init` ឱ្យស្អាត (គ្មាន untracked ឬ temp files)
- [ ] ផ្ទៀងផ្ទាត់ថា `README.md` និងឯកសារ Wiki ត្រូវបាន commit និង push រួចរាល់

## 2. Backend Restart & Health
- [ ] ចាប់ផ្តើម `node backend/src/server.js` ឡើងវិញ និងផ្ទៀងផ្ទាត់ថា server ដំណើរការធម្មតា

## 3. Cross-Account Isolation (`ramorn` vs `so kha`)
- [ ] ចូលប្រើ (Log in) គណនី Admin A (`ramorn`) រួចបង្កើតយ៉ាងហោចណាស់ farm, plot, crop, input និង activity មួយ
- [ ] ចាកចេញ (Log out) រួចផ្ទៀងផ្ទាត់ថា state ទិន្នន័យនៅ frontend reset ទៅទទេ
- [ ] ចុះឈ្មោះ/ចូលជា Admin B (`so kha`) រួចផ្ទៀងផ្ទាត់ថា summary cards និង tables (`farms`, `plots`, `crops`, `inputs`, `activities`) ចាប់ផ្តើមនៅ `0` ឬទទេ
- [ ] ផ្ទៀងផ្ទាត់ថា `GET /api/auth/logs` ត្រឡប់មកតែ `admin_audit_logs` របស់គណនី B ប៉ុណ្ណោះ
- [ ] សាកល្បង `PUT` / `DELETE` លើ record ID របស់គណនី A ខណៈ authenticated ជាគណនី B រួចផ្ទៀងផ្ទាត់ថាចេញ `404`

## 4. Persistence & Cleanup Checks
- [ ] Restart `node backend/src/server.js` ម្ដងទៀត រួចផ្ទៀងផ្ទាត់គណនីទាំងពីរក្រោយ reload
- [ ] ផ្ទៀងផ្ទាត់ការសម្អាត `activity_inputs` ពេល `DELETE /api/activities/:id` និងអាកប្បកិរិយា `inputs.stock_qty` (តាម Issue B)
- [ ] បិទ Issue #6 ជាមួយភស្តុតាងតេស្ត រួចបើក PR ពី `feat/frontend-init` ចូល `main`
