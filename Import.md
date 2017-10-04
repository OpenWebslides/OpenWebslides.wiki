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

Snippet for Veerle's decks:

```
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 1 - introduction only').import('https://github.com/OpenWebslides-Content/Digital-imaging-techniques--part-1-introduction-only.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 1.2 basic principles').import('https://github.com/OpenWebslides-Content/Digital_imaging_techniques_part_1-2_basic_principles.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 1.3 processing and analysis').import('https://github.com/OpenWebslides-Content/Digital_imaging_techniques_part_1-3_processing_and_analysis.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 2.1 SEM intro').import('https://github.com/OpenWebslides-Content/DIT_part_2-1_SEM_intro.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 2.2 SEM principles').import('https://github.com/OpenWebslides-Content/DIT_part_2-2_SEM_principles.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 2.3 ESEM').import('https://github.com/OpenWebslides-Content/DIT_part_2-3_ESEM.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 3.1 CT basic principles').import('https://github.com/OpenWebslides-Content/DIT_part_3-1_CT_basic_principles.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 3.2 source and detector').import('https://github.com/OpenWebslides-Content/DIT_part_3-2_source_and_detector.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 3.3 artifacts and considerations').import('https://github.com/OpenWebslides-Content/DIT_part_3-3_artifacts_and_considerations.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 3.4 applications A').import('https://github.com/OpenWebslides-Content/DIT_part_3-4_applications.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 3.5 applications B').import('https://github.com/OpenWebslides-Content/DIT_part_3-5_applications_B.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 3.6 applications C').import('https://github.com/OpenWebslides-Content/DIT_part_3-6_applications_C.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 4.1 NI Eberhard').import('https://github.com/OpenWebslides-Content/DIT_part_4-1_NI_Eberhard.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 4.2 NI').import('https://github.com/OpenWebslides-Content/DIT_part_4-2_NI.git')
DeckService.new(Deck.new :owner => user, :name => 'Digital Imaging Techniques 4.3 NI euromat').import('https://github.com/OpenWebslides-Content/DIT_part_4-3_NI_euromat.git')
```