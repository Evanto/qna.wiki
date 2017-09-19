app/assets/javascripts/votes.coffee:
```
votes = ->
  $(document).on 'click', '.vote-link', (e) ->
    e.preventDefault();

    value = $(this).data('value')
    votable_id = $(this).data('votableId')
    votable_type = $(this).data('votableType')

    $.ajax
      type: "POST"
      url: "/votes"
      data:
        value: value
        votable_id: votable_id
        votable_type: votable_type
      success: (rating) ->
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .reset-vote-link').show()
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .vote-link').hide()
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .rate').html(rating)
      error: ->
        $('div.errors').html('Something is wrong.')

  $(document).on 'click', '.reset-vote-link', (e) ->
    e.preventDefault();

    votable_id = $(this).data('votableId')
    votable_type = $(this).data('votableType')

    $.ajax
      type: "DELETE"
      url: "/votes/reset?" + $.param({"votable_id": votable_id, "votable_type" : votable_type})
      success: (rating) ->
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .vote-link').show()
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .reset-vote-link').hide()
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .rate').html(rating)
      error: ->
        $('div.errors').html('Something is wrong.')

$(document).on('turbolinks:load', votes)
$(document).on('page:load', votes)
$(document).on('page:update', votes)
```

` $.ajax` - performs an Ajax request (an asynchronous HTTP request)
`url: "/votes"` - a string containing the URL to which the request is sent
```
      data:
        value: value
        votable_id: votable_id
        votable_type: votable_type
```
- data to be sent to server (type: PlainObject or String or Array)
```
      success: (rating) ->
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .reset-vote-link').show()
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .vote-link').hide()
        $('#' + votable_type.toLowerCase() + '_' + votable_id + ' .rate').html(rating)
```
- a function to be called if the request succeeds

#### Links:
[ jQuery.ajax()](http://api.jquery.com/jQuery.ajax/)

