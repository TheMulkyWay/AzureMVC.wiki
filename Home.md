## PICK AND MIX
A mash up between the command line, visual studio Team Explorer and Git GUI to
see how I could break things.

Created as Visual Studio ASP.NET MVC as hosted in Azure under a free subscription.
Contributor rights granted to a second user via Azure IAM.

Repository created manually on GitHub site and used command line suggestion
"_git remote add origin git@github.com:TheMulkyWay/AzureMVC.git_"

then "_git push -u origin master_" { which reported public key was incorrect }

Inspecting git config with "_git config --global --edit_" showed i was using another name/email value pair
that i had created with the purpose of 'being two people' to simulate some basic collaboration steps
with another person.  - so I tripped myself-up.

I updated my global git setting to "me, not the other person I was using to simulate a second user"


Things didn't fall into place until I decide to open/use Git GUI in the project directory
and force a push, after which the command line push to origin and Visual Studios Team Explorer
Synchronisation both started behaving.

Just on a practical basis Git GUI tool was blunt but allowed me to go back to managing things is Team Explorer