
***
# Headers

```
# h1
## h2
### h3
#### h4
##### h5
###### h6
```

# h1
## h2
### h3
#### h4
##### h5
###### h6

# Images

```
![Gravatar](https://github.com/gabrieloshiro/markdown/wiki/images/gravatar.jpeg)
```
![Gravatar](https://github.com/gabrieloshiro/markdown/wiki/images/gravatar.jpeg)

## Relative links

```
[[images/gravatar.jpeg]]
```
[[images/gravatar.jpeg]]

Since this image was saved in the folder "wiki/images" we can access it just by adding "./images" to it. However if we were to access the same image from the README file, we would navigate the directory tree first and use `[[../../wiki/images/gravatar.jpeg]]`. 

# Images with links

```
[[[/images/gravatar.jpeg|width=50px]]][1]

[1]: http://www.inf.ufrgs.br
```

[[[/images/gravatar.jpeg|width=50px]]][1]

[1]: http://www.inf.ufrgs.br/~gozardo

```
[[[/images/gravatar.jpeg|width=50px]]](http://www.inf.ufrgs.br/~gozardo)
```

[[[/images/gravatar.jpeg|width=50px]]](http://www.inf.ufrgs.br/~gozardo)

## Images with size

[[/images/gravatar.jpeg|width=50px]]

```
[[/images/gravatar.jpeg|width=50px]]
```

# Tables

```
| Regular Column | Long Column |
| -------------- | ----------- |
| Small amount | So much stuff that it makes it so that I have to scroll which is really bad for quick readability. |
```

| Regular Column | Long Column |
| -------------- | ----------- |
| Small amount | So much stuff that it makes it so that I have to scroll which is really bad for quick readability. |

```
| Regular Column | Long Column |
| -------------- | ----------- |
| Small amount | So much stuff that it makes it so that I have to scroll <br/> which is really bad for quick readability (now using an amazing break line). |
```

| Regular Column | Long Column |
| -------------- | ----------- |
| Small amount | So much stuff that it makes it so that I have to scroll <br/> which is really bad for quick readability (now using an amazing break line). |