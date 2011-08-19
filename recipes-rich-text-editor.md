# Adding a Rich Text Editor

## CKEditor on Rails 3.1

Include the `ckeditor-rails` gem in your 'Gemfile':

    gem "ckeditor-rails"

Once added update your bundle.

    $ bundle install

On you application configuration files (`config/typus`) you can now enable this
new template where needed. Eg.

    Post:
      fields:
        default: title
        form: title, content
        options:
          templates:
            content: text_with_ckeditor

## CKEditor on Rails 3.0

Download [CKEditor][ckeditor] and unpack it into `public/vendor`.

    $ mkdir -p public/vendor
    $ cd public/vendor
    $ curl -O http://download.cksource.com/CKEditor/CKEditor/CKEditor%203.6.1/ckeditor_3.6.1.tar.gz
    $ tar xvzf ckeditor_3.6.1.tar.gz
    $ rm ckeditor_3.6.1.tar.gz

On you application configuration files (`config/typus`) you can now enable this
new template where needed. Eg.

    Post:
      fields:
        default: title
        form: title, content
        options:
          templates:
            content: text_with_ckeditor

[ckeditor]: http://ckeditor.com/
