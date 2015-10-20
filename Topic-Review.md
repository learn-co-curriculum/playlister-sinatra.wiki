# Sinatra Playlister Topic Review

### Learning Objectives

1. Create ActiveRecord migrations.
2. Use ActiveRecord associations. 
3. Create views and forms.
4. Pass messages to the view.


### SETUP

Before the lab-review begins:

1. Create your migrations

	+ CreateArtists
	
	```ruby
	class CreateArtists < ActiveRecord::Migration
	  def change
	    create_table :artists do |t|
	      t.string :name
	    end
	  end
	end
	```

	+ 	CreateSongs
	
	```ruby
	class CreateSongs < ActiveRecord::Migration
     def change
       create_table :songs do |t|
         t.string :name
       end
     end
   end
	```
	
	+ CreateGenres

	```ruby
	class CreateGenres < ActiveRecord::Migration
     def change
       create_table :genres do |t|
         t.string :name
       end
     end
   end
	```
	
	+ AddArtistToSongs
	
	```ruby
	class AddArtistToSongs < ActiveRecord::Migration
     def change
       add_column :songs, :artist_id, :integer
     end
   end
	```
	
	
	+ CreateSongGenres
	
	```ruby
	class CreateSongGenres < ActiveRecord::Migration
     def change
       create_table :song_genres do |t|
         t.integer :song_id
         t.integer :genre_id
       end
     end
   end
	```
	
2. Create your models
	
	+ Artist.rb
	
	```ruby
	class Artist < ActiveRecord::Base
     has_many :songs
     has_many :genres, :through => :songs

     def slug
       name.downcase.gsub(" ","-")
     end

     def self.find_by_slug(slug)
       Artist.all.find{|artist| artist.slug == slug}
     end
   end
	```
	
	+ Song.rb

	```ruby
	class Song < ActiveRecord::Base
     belongs_to :artist
     has_many :song_genres
     has_many :genres, :through => :song_genres

     def slug 
       name.downcase.gsub(" ","-")
     end

     def self.find_by_slug(slug)
       Song.all.find{|song| song.slug == slug}
     end
   end
	```
	
	+ Genre.rb

	```ruby
	class Genre < ActiveRecord::Base
     has_many :song_genres
     has_many :songs, :through => :song_genres
     has_many :artists, :through => :songs

     def slug
       name.downcase.gsub(" ","-")
     end

     def self.find_by_slug(slug)
       Genre.all.find{|genre| genre.slug == slug}
     end
   end
	```
	
	+ SongGenre.rb

	```ruby
	class SongGenre < ActiveRecord::Base
     belongs_to :genre
     belongs_to :song
   end
	```
3. Seeds.rb

	```ruby
	LibraryParser.parse
	```

4. config.ru

	```ruby
	require './config/environment'

   if ActiveRecord::Migrator.needs_migration?
     raise 'Migrations are pending. Run `rake db:migrate` to resolve the issue.'
   end

   use Rack::MethodOverride

   use GenresController
   use ArtistsController
   use SongsController
   run ApplicationController
	```
	
5. Create your controllers

	+ ArtistsController

	```ruby
	
	class ArtistsController < ApplicationController

     get '/artists' do
       @artists = Artist.all
       erb:'artists/index'
     end

     get '/artists/:slug' do
       @artist = Artist.find_by_slug(params[:slug])
       erb :'artists/show'
     end
   end
	```
	
	+ GenresController

	```ruby
	class GenresController < ApplicationController
     get '/genres' do
       @genres = Genre.all
       erb :'genres/index'
     end

     get '/genres/:slug' do
       @genre = Genre.find_by_slug(params[:slug])
       erb :'/genres/show'
     end
   end
	```
	
	+ SongsController
	
	```ruby
	class SongsController < ApplicationController

     get '/songs' do
       @songs = Song.all
       erb :'/songs/index'
     end

     get '/songs/new' do
       erb :'/songs/new'
     end

     get '/songs/:slug' do
       @song = Song.find_by_slug(params[:slug])
       erb :'songs/show'
     end

     post '/songs' do
       @song = Song.create(:name => params["Name"])
       @song.artist = Artist.find_or_create_by(:name => params["Artist Name"])
       @song.genre_ids = params[:genres]
       @song.save

       erb :'songs/show', locals: {message: "Successfully created song."}
     end

     get '/songs/:slug/edit' do
       @song = Song.find_by_slug(params[:slug])

       erb :'songs/edit'
     end

     patch '/songs/:slug' do
       @song = Song.find_by_slug(params[:slug])
       
       @song.update(params[:song])

       @song.artist = Artist.find_or_create_by(name: params[:artist][:name])
       @song.save

       erb :'songs/show', locals: {message: "Song successfully updated."}
     end
    end
	```
	
	**NOTE:** Talk about why the order of the methods matter! The lazy interpreter will stop when it thinks it found the right url. We need to have the `/songs/new` route before `/songs/:slug`.

6. Create your views
	+ Artist/index.erb

	```erb
	<% @artists.each do |artist| %> 
     <li> <a href="/artists/<%= artist.slug %>"> <%= artist.name %> </a></li> 
   <% end %>
	```
	
	+ Artist/show.erb

	```erb
	<ul>
     <% @artist.songs.each do |song| %>
       <li><a href="/songs/<%= song.slug %>"><%= song.name %> </a></li>
     <% end %>
   </ul>

   <ul>
      <% @artist.genres.each do |genre| %>
       <li><a href="/genres/<%= genre.slug %>"><%= genre.name %> </a></li>
     <% end %>
   </ul>
	```
	
	+ Songs/index.erb
	 
	```erb
	<% @songs.each do |song| %> 
     <li> <a href="/songs/<%= song.slug %>"> <%= song.name %> </a></li> 
   <% end %>
	```
	+ Songs/show.erb

	```erb
	<h1> <%= @song.name %> </h1>

   <a href="/artists/<%= @song.artist.slug %>"> <%= @song.artist.name %> </a>

   <% @song.genres.each do |genre| %>
     <a href="/genres/<%= genre.slug %>"><%= genre.name %> </a>
   <% end %>
	```
	
	
	+ Genres/index.erb
	 
	```erb
	<% @genres.each do |genre| %>
     <li><a href="/genres/<%= genre.slug %>"> <%= genre.name %></a></li>
   <% end %>
	```
	+ Genres/show.erb

	```erb
	<ul>
     <% @genre.songs.each do |song| %>
       <li><a href="/songs/<%= song.slug %>"><%= song.name %> </a></li>
     <% end %>
   </ul>

  <ul>
      <% @genre.artists.each do |artist| %>
        <li><a href="/artists/<%= artist.slug %>"><%= artist.name %> </a></li>
      <% end %>
  </ul>
	```
	
+ run `Bundle`
+ run `rake db:migrations`
+ run `rake db:seed`
	
### Review

Most important part of this topic review is, how to create a new and edit form and how to render a message.

1. Songs/new.erb

	```erb
	<h1>Add a New Song</h1>

  <form action="/songs" method="POST">
     <label> Artist Name </label>
     <input type="text" name="Artist Name"> </br>

     <label> Song Name </label>
     <input type="text" name="Name"> </br>

     <label> Genres </label>
     <% Genre.all.each do |genre| %>
       <input id="<%= genre.name %>" type="checkbox" name="genres[]" value="<%= genre.id %>">
     <% end %>

     <input type="submit" value="Create">
  </form>
	```
	**Note:** This new route will create a new song with the title we entered into our form. If the artist exists in our database it will take that artists and use that as the songs artist or if the artists does not exist it will create a new artist with the name we added to our form and add all the genres we clicked on our form. The next step would be to add the required message to the top of our `songs/show.erb`.
	
	```erb 
	<% unless locals.empty? %>
	  <%= message %>
	<% end %>
	```

2. Songs/edit.erb

	```erb
	<h1>Edit <%= @song.name %></h1>

   <form action="/songs/<%= @song.slug %>" method="POST">
     <input type="hidden" name="_method" value="PATCH">

     <label for="name">Name</label>
     <input type="text" name="song[name]" id="name" value="<%= @song.name %>">

     <label for="artist_name">Artist Name</label>
     <input type="text" name="artist[name]" value="<%= @song.artist.name %>" id="artist_name">

     <% Genre.all.each do |genre| %>
       <label><%= genre.name %></label>
       <input type="checkbox" name="song[genre_ids][]" value="<%= genre.id %>" id="<%= genre.name %>" <%='checked' if @song.genres.include?(genre) %>>
     <% end %>

     <input type="submit" value="Save">
   </form>
	```
	
**NOTE:** Talk about the hidden input type and the value being patch and why we need them here and also about the `name` and `value` attributes.

Depending on which action you used `edit` or `update` the message you display will change, because it gets passed through the controller.
	
All the test should be passing now!