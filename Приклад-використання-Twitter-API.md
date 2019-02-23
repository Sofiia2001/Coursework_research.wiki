`
def get_user_friends(consumer_key, consumer_secret, access_token, access_token_secret, user):
    auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
    auth.set_access_token(access_token, access_token_secret)

    api = tweepy.API(auth)
    friends_dict = {}

    for friend in tweepy.Cursor(api.friends, screen_name='@' + user).items():
        if friend.location != '':
            friends_dict[friend.screen_name] = friends_dict.get(friend.screen_name, friend.location)

    return friends_dict
`
Дана функція репрезентує роботу з Twitter API, вибираючи за ніком юзера, його друзів і локації. 