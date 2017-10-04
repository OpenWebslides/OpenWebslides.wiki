# Import

Importing an existing webslides deck is officially not supported. However, there is functionality available within the platform to do this.

```
# SSH into the platform
$ ssh openwebslides@owsdev.ugent.be
$ cd OpenWebslides

# Open up a Rails console
$ docker-compose exec app bundle exec rails console

# Find the user to which the deck will belong
> user = User.find_by :email => 'foo@bar.com'

# Import the deck
DeckService.new(Deck.new :owner => user, :name => 'Deck name').import('http://path/to/git/repository.git')
```

If you encounter any errors while importing, the deck will not be created. Those errors usually exist because an asset reference was invalid (see stacktrace and exception message). Fix these references in the repository's `index.html` before trying again.