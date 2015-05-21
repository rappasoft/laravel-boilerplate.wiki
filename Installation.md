To install L5-Boilerplate, you will need to first obtain it. This can be done with two methods
### Git (preferred)
This method allows for easy upgrades to L5-Boilerplate, whilst still allowing you to track your own changes via Git

1. Clone the repository using `git clone https://github.com/rappasoft/laravel-5-boilerplate.git`. By default the boilerplate will be downloaded into a new directory called `laravel-5-boilerplate`. To change this, specify the folder name, for example: `git clone <project url> my-laravel-project`
2. Run the setup commands, listed below
3. If you want to track your own changes using git, continue reading these instructions
4. Create a new github repositiory
5. From your code directory run `git remote add github YOUR_GITHUB_URL`
6. Make a change in your repository, and run `git push -u github master`
7. To push changes to your repository, run `git push`
8. To pull an update from this repository, run `git fetch origin`

### Download
This method makes updating much more difficult, however it is easier. Simply [download the repository](https://github.com/rappasoft/laravel-5-boilerplate/archive/master.zip) and unzip it in the correct location. Now run the Setup Commands below

### Setup Commands
1. `composer install`
2. `npm install`
3. Create .env file (example below)
4. `php artisan key:generate`
5.  In `config/database.php`, set up a database
6. `php artisan migrate`
7. In `database/seeds/UserTableSeeder.php`, edit the information to create your administrator user and a default user. 
8. `php artisan db:seed`
9. run `gulp` or `gulp watch` (Install gulp (sudo npm install -g gulp) if needed)