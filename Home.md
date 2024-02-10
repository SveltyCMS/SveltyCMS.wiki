Welcome to the SveltyCMS wiki 

SveltyCMS is a powerful CMS (Content Management System) that uses the SvelteKit 2 CMS framework and MongoDB for its backend. It's lightning-fast, flexible, and designed for ease of use while providing a headless backend. The CMS offers full typescript support, allowing easy implementation for new collections, and diverse available widgets. The interface is user-friendly as it's designed for managing content effectively. The fields offer comprehensive translation, customization, and access restriction handled by Lucia auth.

Technologies used in the CMS include:

[SvelteKit 2 CMS](https://svelte.dev/): A contemporary framework for creating applications.
[MongoDB](https://www.mongodb.com/): A high-performance non-relational database used for scalability and flexibility.
[Tailwindcss](https://tailwindcss.com/): Used for styling along with a [skeleton UI toolkit](https://www.skeleton.dev/), allowing the CMS to be quickly optimized to the user's needs.
[skeleton theme generator](https://www.skeleton.dev/docs/generator): If you require a different look for the theme.
Easy Installation
It's easy to get SveltyCMS up and running on your system. Below are the steps for getting started:

1. Clone the repository
You will need to clone the repository first. It can be cloned using Git which can be downloaded [here](https://git-scm.com/downloads). Run the following commands to clone and navigate into the directory:

bash

git clone https://github.com/Rar9/SveltyCMS.git
cd SveltyCMS
2. Install Dependencies
Next, you'll have to install all the dependencies for the project. The project requires Node.js version 18.13 or higher along with npm.

bash

npm install   # installs all required package dependencies
# If Post Install script is disabled, then also run the following
# npm run inlang    # build available system languages
3. Setup The Environment
To set up the environment, you need to rename the `.env.example` file to `.env`. Fill in the database credentials, SMTP & HOST settings for emails, and API tokens for requires widgets.

4. Launch The Application
You can run the application for development or production. Here are the most commonly used commands:

bash

npm run dev       # run development on localhost:5173
npm run build     # build for production
npm run preview   # to run preview on localhost:4173
Note: Refer to `package.json` for more commands related to development, build, preview, format, lint, and testing.

This will guide you through on how to easily setup SveltyCMS.
