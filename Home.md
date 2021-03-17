Source reference: https://hubs.mozilla.com/docs/hubs-cloud-custom-clients.html

It's also helpful to search for key words in the code in the official Mozilla Hubs Github repository (https://github.com/mozilla/hubs) first, to find what you're looking for, and then open the target files on your dev workstation.

First time setup:
		
	Clone the hubs code repository to your local workstation
		
		git clone git@github.com:RustyXP/hubs.git
		
	cd to your hubs directory from the command line
		
	Install all the necessary Node packages by running:
		
		npm ci
				
		NOTE: this usually takes a couple minutes to get going and can take up to 15 minutes to complete!
		NOTE: You're going to get security notifications. Since it's a totally open social platform, they don't seem too concerned about patching anything.

	Log in with an admin ID via the command line:

		npm run login
			Host: virtual.seateaimprov.com

	Run each time you develop:

		npm start

	Use your browser to navigate to the local hubs instance:
		https://localhost:8080/ 
		
	OR jump straight to a room:
		Add the following prefix:
			hub.html?hub_id=[room code]
		
		Example:
			https://localhost:8080/hub.html?hub_id=EbYFcj2
			
	 When you're ready to deploy your custom code to AWS run:
		npm run deploy
	
FYI:
	
	To revert back to the Mozilla standard code:
		npm run undeploy
	
	If you want to merge in the latest Mozilla code:
		git remote -v
		git fetch upstream
		git checkout hubs-cloud
		git merge upstream/hubs-cloud
	
	If you want to force your fork to match upstream
		git fetch upstream
		git reset --hard upstream/master
		git reset --hard upstream/hubs-cloud

	If you want to log out run:
		npm run logout

Custom changes:
Sound effects disabled by default
Default walk speed set to 0.5 
Avatar interaction buttons (Mute, Hide, Kick) removed from the Spacebar Menu (use the User Menu in the top right instead)
Teleport Delay - You have to hold the button down for three seconds instead of 0.25 seconds to confirm a teleport.

Quirks to note:
Make sure you use https://localhost:8080/ not the dev server's IP address, or you'll get cross-domain errors, and things like the magic link invitation requests won't work.

Once you've logged in with your admin ID, create a room on the dev instance. Don't click on existing rooms from the production server or you'll be brought to the production server, and your custom changes won't work until you deploy to production.  
	https://localhost:8080/hub.html?hub_id=nxLhdp9

The dev environment is set up to automatically recompile changes after you save the files.