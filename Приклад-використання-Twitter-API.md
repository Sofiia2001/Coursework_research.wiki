
    auth = tweepy.OAuthHandler('CONSUMER_KEY', 'CONSUMER_SECRET')
    auth.set_access_token('ACCESS_TOKEN', 'ACCESS_TOKEN_SECRET')

    api = tweepy.API(auth)
    friends_dict = {}

    for friend in tweepy.Cursor(api.friends, screen_name='@' + 'USERNAME').items():
        if friend.location != '':
            friends_dict[friend.screen_name] = friends_dict.get(friend.screen_name, friend.location)



Дана функція репрезентує роботу з Twitter API, вибираючи за ніком юзера, його друзів і локації. 