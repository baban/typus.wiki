# Adding a Rich Text Editor

## Rails 3.1

## Rails 3.0

Download [CKEditor][ckeditor] and unpack it into `public/vendor`.

    $ mkdir -p public/vendor
    $ cd public/vendor
    $ curl -O http://download.cksource.com/CKEditor/CKEditor/CKEditor%203.6.1/ckeditor_3.6.1.tar.gz
    $ tar xvzf ckeditor_3.6.1.tar.gz
    $ rm ckeditor_3.5.1.tar.gz

Now, on your appliation create the template `_rich_text.html.erb` under the
admin templates folder: `app/views/admin/templates`.

    <% content_for :javascripts do %>
      <%= javascript_include_tag '/vendor/ckeditor/ckeditor' %>
    <% end %>

    <%
      custom = { :rows => @resource.typus_options_for(:form_rows), :class => "ckeditor" }
      options = options.merge!(custom)
    %>

    <li id="<%= attribute %>">
      <%= form.label attribute, label_text.html_safe %>
      <%= form.text_area attribute, options %>
    </li>

On you application configuration files (`config/typus`) you can now enable this
new template where needed.

    Post:
      fields:
        default: title
        form: title, content
        options:
          templates:
            content: rich_text

[ckeditor]: http://ckeditor.com/
