# Salon Web Admin App (Laravel 9.2)![Uploading Captura de tela 2025-11-04 120233.png…]()
<img width="1896" height="919" alt="Captura de tela 2025-11-04 120136" src="https://github.com/user-attachments/assets/7433ce69-00f3-4a98-bf18-bd22996321c3" />
<img width="1891" height="913" alt="Captura de tela 2025-11-04 120117" src="https://github.com/user-attachments/assets/b08241b2-6765-42d3-a95e-0172cd18bb09" />
<img width="1901" height="913" alt="Captura de tela 2025-11-04 120157" src="https://github.com/user-attachments/assets/a1beef13-897d-4e31-85ae-02b59157332b" />


#### Run Below Command For PHP Code Styling

- "pre-commit": "./vendor/bin/pint"

## Setup Steps

- `cp .env.example .env`
- `composer install`
- `npm install`
- `npm run prod` or `npm run dev`
- `APP_URL=http://127.0.0.1` || `MIX_ASSET_URL=http://127.0.0.1` path should be change in .env

## Database Setup

- configure db config in .env file
  - `DB_DATABASE=salon`
  - `DB_USERNAME`
  - `DB_PASSWORD`
- Run `php artisan migrate:fresh --seed` command for add all tables to your database

##### Seprate Command

- `php artisan migrate`
- `php artisan db:seed` (get error when data already inserted)
- `php artisan migrate:fresh` (existing database fresh table)

After Setup DB then run below project run command

## Project Run

- `php artisan serve`

## Features

- Service Provider Based
- Services
- Subscription Module
- Product Inventory Feature Used With Bagisto
- Fork Starter Kit By nasirkhan/laravel-starter
- Design System Used With Hope UI Pro
- Font Awsome Icon
- Moduler Code
- Api Based All Modules
- Test Cases
- Setup Wizard
- Vue Based Form In Frontent
- React Based Future Plan

## (Saas System)

- Company Based Setting
- Company Based Login
- Company Based All tables & there recoreds

## Figma

- DFD Diagram
- ERD Diagram
- App Design
- Typography

## Plugins

- Datatable
- Flatpicker
- Bootstrap
- Vue
  - Vee Validate
  - Pinia
  - Vue Store

## Calender

eventSources: [{events: function() {
console.log('fetching...');
return [];
}}]

function invokeMethod() {
ec.refetchEvents();
}

onClick="invokeMethod"

removeEventById( id )
addEvent( event )
updateEvent( event )
{
id: 1,
start: 00:00,
end: 00:00,
title: 'Event Title 1',
editable: true,
yoga_event_id: null,
backgroundColor: '',
color: '',
extendedProps: {}
}

## Resources When You Are creating api

https://laravel.com/docs/9.x/eloquent-resources

## Module Generator

https://github.com/nasirkhan/laravel-starter
php artisan module:build NotificationTemplates

## Single File Creation

https://docs.laravelmodules.com/v9/artisan-commands

## How to use store

// Store
import { useCounterStore } from '../store/'
const store = useCounterStore()

const doubleValue = computed(() => store.doubleCount)

setInterval(() => {
store.increment()
}, 500);

Translation In PHP File
\_\_('save_form')

\_\_('constant.title']

Blade

@lang('are_you_sure?') change to {{ __('constant.title') }}

Vue
$t('constant.lbl_type')

vue props
:label="$t('constant.lbl_type')"

{{ $t('constant.lbl_type') }}

"husky": {
"hooks": {
"pre-push": "php artisan test"
}
}
