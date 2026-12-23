# Application Testing Checklist

បញ្ជីផ្ទៀងផ្ទាត់មុនបិទ Issue #6 និងមុនបង្កើត Pull Request ពី `feat/frontend-init` ចូល `main`[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span)។

## 1. Clean Repo Check
- [ ] ពិនិត្យ `git status -s` នៅលើ branch `feat/frontend-init` ឱ្យស្អាត (គ្មាន untracked ឬ temp files)[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)
- [ ] ផ្ទៀងផ្ទាត់ថា `README.md` និងឯកសារ Wiki ត្រូវបាន commit និង push រួចរាល់[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)

## 2. Backend Restart & Health
- [ ] ចាប់ផ្តើម `node backend/src/server.js` ឡើងវិញ និងផ្ទៀងផ្ទាត់ថា server ដំណើរការធម្មតា[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span)[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span)

## 3. Cross-Account Isolation (`ramorn` vs `so kha`)
- [ ] ចូលប្រើ (Log in) គណនី Admin A (`ramorn`) រួចបង្កើតយ៉ាងហោចណាស់ farm, plot, crop, input និង activity មួយ[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span)
- [ ] ចាកចេញ (Log out) រួចផ្ទៀងផ្ទាត់ថា state ទិន្នន័យនៅ frontend reset ទៅទទេ[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span)[span_27](start_span)[span_27](end_span)[span_28](start_span)[span_28](end_span)
- [ ] ចុះឈ្មោះ/ចូលជា Admin B (`so kha`) រួចផ្ទៀងផ្ទាត់ថា summary cards និង tables (`farms`, `plots`, `crops`, `inputs`, `activities`) ចាប់ផ្តើមនៅ `0` ឬទទេ[span_29](start_span)[span_29](end_span)[span_30](start_span)[span_30](end_span)[span_31](start_span)[span_31](end_span)[span_32](start_span)[span_32](end_span)
- [ ] ផ្ទៀងផ្ទាត់ថា `GET /api/auth/logs` ត្រឡប់មកតែ `admin_audit_logs` របស់គណនី B ប៉ុណ្ណោះ[span_33](start_span)[span_33](end_span)[span_34](start_span)[span_34](end_span)[span_35](start_span)[span_35](end_span)
- [ ] សាកល្បង `PUT` / `DELETE` លើ record ID របស់គណនី A ខណៈ authenticated ជាគណនី B រួចផ្ទៀងផ្ទាត់ថាចេញ `404`[span_36](start_span)[span_36](end_span)[span_37](start_span)[span_37](end_span)[span_38](start_span)[span_38](end_span)[span_39](start_span)[span_39](end_span)

## 4. Persistence & Cleanup Checks
- [ ] Restart `node backend/src/server.js` ម្ដងទៀត រួចផ្ទៀងផ្ទាត់គណនីទាំងពីរក្រោយ reload[span_40](start_span)[span_40](end_span)[span_41](start_span)[span_41](end_span)[span_42](start_span)[span_42](end_span)[span_43](start_span)[span_43](end_span)
- [ ] ផ្ទៀងផ្ទាត់ការសម្អាត `activity_inputs` ពេល `DELETE /api/activities/:id` និងអាកប្បកិរិយា `inputs.stock_qty` (តាម Issue B)[span_44](start_span)[span_44](end_span)[span_45](start_span)[span_45](end_span)
- [ ] បិទ Issue #6 ជាមួយភស្តុតាងតេស្ត រួចបើក PR ពី `feat/frontend-init` ចូល `main`[span_46](start_span)[span_46](end_span)[span_47](start_span)[span_47](end_span)[span_48](start_span)[span_48](end_span)[span_49](start_span)[span_49](end_span)
