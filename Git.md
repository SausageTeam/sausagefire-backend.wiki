1. Clone this project (only clone once)
```
git clone https://github.com/SausageTeam/sausagefire-backend.git
```
2. I will create a new release_DATE branch every day. Follow those steps: 
```bash
git checkout develop

git pull origin develop

git checkout -b yourname/feature
```
3. After you pull everything from the daily release branch. Start Code.
```bash
# add whatever you code (locally)
git add .

# commit (locally)
git commit -m "say what you do for this commit"

# push to GitHub (remote)
git push origin yourname/feature
```
4. Raise Pull Request

Reference from [BaconFireTeam wiki page](https://github.com/BaconFireTeam/OnboardWebApp-Frontend/wiki/Git)