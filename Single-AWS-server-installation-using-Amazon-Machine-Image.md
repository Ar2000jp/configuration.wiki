These are installation instructions for the [edX Production Stack](https://github.com/edx/configuration/wiki/edX-Production-Stack) using a pre-installed AMI for Amazon Web Services. For other Production Stack installation instructions, see [here](https://github.com/edx/configuration/wiki/edX-Production-Stack).

* The latest public AMIs are available in the following regions:
    * us-east-1: **ami-dbd0eeb2**
    * eu-west-1: **ami-aab442dd**   <--- not found
    * ap-southeast-1: **ami-9c7a2cce**
    * us-west-1: **ami-704d7035**
* We recommend selecting an m1.medium instance.
* After launching the server you can connect to the LMS on **port 80** and Studio on **port 18010**
* The default login is user: staff@example.com password: edx

*Once the server is launched see [edX-Managing-the-Production-Stack](https://github.com/edx/configuration/wiki/edX-Managing-the-Production-Stack) for how to manage and update the server once it is running*

*If you want to adjust the look of your edX instance, followw the steps here: [Apply Stanford Theming](https://github.com/edx/configuration/wiki/Launching-the-Stanford-Online-theme)*
