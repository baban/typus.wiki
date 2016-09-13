## Typus User Guide

Typus is a control panel for Rails applications to allow trusted users edit structured content.

It’s not a CMS with a full working system but it provides a part of the system: authentication, permissions and basic look and feel for your websites control panel. So using Rails with Typus lets you concentrate on your application instead of the bits to manage the system.

Typus is the “old latin” word for type which stands for:

    A category of people or things having common characteristics.


## Key Features

   * Built-in Authentication and Access Control Lists.
   * CRUD and custom actions for your models on a clean interface.
   * Internationalized interface.
   * Internationalized interface (See available translations)
   * Customizable and extensible templates.
   * Integrated paperclip and dragonfly attachments viewer.
   * Support for Kaminari and WillPaginate.
   * Supports Rails 4.0 and 3.2.
   * Tested with SQLite3, MySQL and PostgreSQL.
   * MIT License, the same as Rails.

## Support

You can directly participate in the support and development of Typus, including new features, by hiring our team to work on your project. We offer customization services for modules and extensions for a fee.

Send your inquiries to contact@typuscmf.com.

## Installation

Before installing make sure your application does not have any controller under controllers/admin as all Typus controllers will be generated there.

To install Typus, edit the application Gemfile and add:

```
gem 'typus'
# Bundle edge Typus instead:
# gem 'typus', :git => 'https://github.com/fesplugas/typus.git'
```

Install the RubyGem using bundler:

```
bundle install
```

Typus expects to have models to manage, so run the generator in order to generate the required configuration files:

rails generate typus

Start the application server, go to http://0.0.0.0:3000/admin and follow the instructions.

By default Typus will not enable any authentication mechanism. If you want to add session authentication you need to run a generator and migrate your application database:

```
rails generate typus:migration
rake db:migrate
```



This generator creates a new model, AdminUser and adds some settings which will be stored under config/typus folder. You can see some options of this generator running the following command:

```
rails generate typus:migration -h
```



If you want to customize views you can copy default views to your application:

```
rails generate typus:views
```
