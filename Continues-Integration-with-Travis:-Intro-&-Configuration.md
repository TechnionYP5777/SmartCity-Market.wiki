### What is it? 
Travis CI is a hosted, distributed continuous integration service used to build and test software projects hosted at GitHub.

### Why do we need it?
For verifying each commit pushed the project's repository is not ruining the build or making some our tests to fail.

### How do we integrate this with our GitHub project?
First you need check in the [travis site](https://travis-ci.com/) - https://travis-ci.com/ and login via your GitHub account.
Now select the repositories you want to enable this tool for. (Admin permissions needed for that)

### Configuring travis
Say hello to .travis.yml - this file includes the "rules" for travis-ci.
For applying this feature for your repo you first need to create this file.
After created, we need to configure some BASIC settings. Do this by adding these lines to your file:

![](https://s28.postimg.org/p63vvpzrh/Capture.png)

(Note: there is A LOT more settings you can add to the .travis.yml file, search the web for more cool stuff and share it with us :) )

### Almost done:
Now add and commit your changes to the .travis.yml file and push it your github repo.
Once it's there you can see travis website for verifying the build went OK.
You should see something like this:

![](https://s23.postimg.org/wylqymmnv/Capture.png)

If something went wrong you can also view the logs of travis during the build to have better understanding of what happend. (also via the travis website)

### Enjoy CI :)

Idan Atias


        

        










