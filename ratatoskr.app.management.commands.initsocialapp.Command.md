# class ratatoskr.app.management.commands.initsocialapp.Command

Command line tool for setting up socialapp logins for the app without having to use the Django Admin panel

# Methods

## handle(self, *args, **options)

Functionality for the command. Prompts the user for the needed keys to setup socialapp logins. Nothing will be written or overwritten until the user says yes to the final prompt.

The command asks for:

- Client id
- Client Secret
- Domain name
- Domain Display Name

Domain name and Domain Display Name is the IP for home by default. This is for developer convenience when working in a dev environment.

After prompting the user for all the needed information, the command will echo all the information given to the command and then ask the user if the information looks write. Upon saying yes, the configuration will be written to the database.

Nothing is written to the database until the user says yes to the final prompt.

If a socialapp is already registered, it will prompt the user if they want to override it.
