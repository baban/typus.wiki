# Custom Actions

You can override and extend Admin::ResourcesController with your methods.
Actions are defined in `config/typus/application.yml`:

    Post:
      ...
      actions:
        index: custom_action
        edit: custom_action_for_an_item

Remember to define permissions on `config/typus/application_roles.yml` to have
access to the new actions.

    admin:
      Post: all

    editor:
      Post: create, read, update, custom_action_for_an_item

Your controller will look like this ...

    class Admin::PostsController < Admin::ResourcesController

      def custom_action
        ...
      end

      def custom_action_for_an_item
        ...
      end

    end

# Custom Action Defined In Controller


	class Admin::UsersController < Admin::ResourcesController
	  def reset_password
	    User.find(params[:id]).send_reset_password_instructions
	    redirect_to :back
	  end
	
	  before_filter do
	    append_resources_action('Reset Password', {:action => 'reset_password'}, {:confirm => Typus::I18n.t("Reset password for %{resource}?", :resource => @resource.model_name.human)})
	  end
	
	end
	
adds in a link at the top of the form for editing the user to reset the password. You still have to 
add permission for this action in the roles.yml file

	admin:
		User: create, read, update, delete, reset_password
