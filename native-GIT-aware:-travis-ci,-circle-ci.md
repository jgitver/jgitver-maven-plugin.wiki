## Travis-ci & circleci

Some good & easy examples of [travis-ci](https://travis-ci.org/) & [circleci](https://circleci.com/) usage for continuous integration with jgtiver-maven-plugin are the jgitver related projects themselves:

- [jgitver](https://github.com/jgitver/jgitver)
- [jgitver-maven-plugin](https://github.com/jgitver/jgitver-maven-plugin)
 
Have a look at the `.travis.yml` & `circle.yml` files to see how to continuously build projects using [jgitver-maven-plugin](https://github.com/jgitver/jgitver-maven-plugin) on those platforms.

## Advantages/drawbacks
:+1:
- easy to use
- build every branch, PR & releases

:-1:
- does not checkout on branches but on SHA1 making jgitver branch qualifiers useless.

