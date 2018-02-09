## Django Settings
To use this, please add below to settings.py

    # Application definition

    INSTALLED_APPS = [
        'django.contrib.admin',
        'django.contrib.auth',
        'django.contrib.contenttypes',
        'django.contrib.sessions',
        'django.contrib.messages',
        'django.contrib.staticfiles',

        'rest_framework',
        'azureAD_auth',
    ]

    REST_FRAMEWORK = {
        'DEFAULT_AUTHENTICATION_CLASSES':[
            'azureAD_auth.auth.AzureADSocialAuthentication',
        ]
    }




## Views to get User data
Simply add the following:

    from django.contrib import admin
    from django.urls import path, include

    urlpatterns = [
        path('admin/', admin.site.urls),
        path('azuread-user/', include('azureAD_auth.urls')),
    ]

There will be only a endpoints for getting user data and updating user data:

    /azuread-user/me/

This endpoint only accepts Get and Put request.

    GET    /azuread-user/me/   Returns user information
    PUT    /azuread-user/me/   Allows update for student_id and library_no

    


## Usage of this authentication app
Any view that implements this authentication and permission class will now require a valid Microsoft Graph API Access token.

To authenticate simply use a Authorization Header with Bearer attached at the start of the token.

![An Example of the Http authorization bearer token header](http://2.bp.blogspot.com/-00b1yV1ww6k/VI3Re21RjcI/AAAAAAAABdM/dcrr1RpyPXM/s1600/WebAPI_Get_With_Tokenheader.JPG)
