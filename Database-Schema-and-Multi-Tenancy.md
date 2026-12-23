# Database Schema and Multi-Tenancy

ឯកសារនេះពិពណ៌នាអំពីរចនាសម្ព័ន្ធតារាង MariaDB និងគោលការណ៍បែងចែកទិន្នន័យតាមគណនី (`admin_id`) នៅលើ branch `feat/frontend-init`។

## Core Tables & Scoping
- `admin_users`: រក្សាទុកគណនី Admin (`id`, credentials, metadata)
- `farms`, `plots`, `crops`, `inputs`, `activities`: ភ្ជាប់ និងត្រង (scope) តាម `admin_id`
- `activity_inputs`: តារាងភ្ជាប់ (join table) រវាង `activities` និង `inputs` (One-to-Many / Many-to-Many)
- `admin_audit_logs`: រក្សាទុកកំណត់ហេតុ login, logout និងសកម្មភាពកែប្រែទិន្នន័យតាមគណនី

## Query & Mutation Rules
- `GET /`: ត្រឡប់ `[]` ប្រសិនបើមិនទាន់ authenticated ឬ scoped ទៅតាម `req.admin.id`
- `POST /`: បញ្ចូល `req.admin.id` ដោយស្វ័យប្រវត្តិ និងផ្ទៀងផ្ទាត់ភាពជាម្ចាស់លើ parent/referenced IDs
- `PUT /:id` & `DELETE /:id`: អនុវត្ត `WHERE id = ? AND admin_id = ?` (ត្រឡប់ `404` ប្រសិនបើមិនមែនជារបស់គណនីបច្ចុប្បន្ន ដើម្បីកុំឱ្យលេចធ្លាយ ID)

## Relationships & Cleanup Notes
- ពិនិត្យ foreign key របស់ `activity_inputs` (`ON DELETE CASCADE` vs manual delete) នៅពេលលុប activity (ភ្ជាប់នឹង Issue B)
- ផ្ទៀងផ្ទាត់ `inputs.stock_qty` ឱ្យស្របតាម business logic មុនពេលបញ្ចប់ការតេស្ត
