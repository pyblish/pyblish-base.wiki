This document is intended for those looking to get a ground-up understanding of what "publishing" means. 

<br>
<br>
<br>

# Overview

To "*publish*" generally means to "*make something public*". As craftsmen, it is important that we make a clear distinction between what is rough and what is presentable; between what is optimal while working and preferable to consumers of our efforts.

In this document, I'll show you where this line goes and how publishing can re-enforce it.

<br>

**Table of contents**

- [Requirements Gathering](#13---requirements-gathering)
- [Writing a validator](#23---writing-a-validator)
- [Validating something](#33---validating-something)

<br>
<br>


#### Downloading the tutorial content

This is the content we will be working with throughout this tutorial. Clone this if you would like to follow along!

 ```cmd
$ git clone https://gist.github.com/53603e9c29799ca6945d.git tutorial1
$ cd tutorial1
```

You can browse the files [**here**](https://gist.github.com/mottosso/53603e9c29799ca6945d).


<br>
<br>
<br>


# 1/3 - Requirements Gathering

Prior to writing any code, it is important to gain an understanding of what it is you are going to write.

We'll be making a collaborative text document and force upon this a fixed set of constraints or requirements that will need to be adhered to whenever the document is to be shared with others.


<br>
<br>
<br>


# 2/3 - Writing A Validator

Let's put the above requirement in terms that a computer can understand. 

The implementation of a requirement is referred to as a *constraint*. Open up your favourite text editor and type this in.

```python
def constraint(text):
    for sentence in text.split(". "):
        if sentence and sentence[0] != sentence[0].upper():
            raise ValueError("\"%s\" did not start with "
                             "a capital letter" % sentence)
```

<br>

#### Test it out

Let's make sure it does what we intended.

```cmd
$ test.py tortoise_and_the_hare_final.md
Passed: "tortoise_and_the_hare_final.md"

$ test.py tortoise_and_the_hare_wip.md
Failed: "tortoise_and_the_hare_wip.md"

"the hare laughed at the tortoise's feet but the tortoise declared, 'i will beat you in a race!' the
 hare replied, 'those are just words" did not start with a capital letter
```


<br>
<br>
<br>


# 3/3 - Validating

The is a common source of error is *change*. We can prove this by making a small change to our text and validating it once more.

**tortoise_and_the_hare.md**

1. On the first line
2. Change `The`
3. To `the`

 ```
the hare laughed at the tortoise's feet but the tortoise declared..
```

4. Save as `tortoise_and_the_hare_wip1.md`
5. Test

 ```cmd
$ test.py tortoise_and_the_hare_wip1.md
Failed: "tortoise_and_the_hare_wip1.md"

"the hare laughed at the tortoise's feet but the tortoise declared, 'I will beat you in a race!'" di
d not start with a capital letter
```

At this point, we know that our change has made the text *invalid* and can take the appropriate action to redeem the error.

**To redeem yourself**

1. Change `the` to `The`

 ```md
The hare laughed at the tortoise's feet but the tortoise declared..
```

2. Save as `tortoise_and_the_hare_wip2.md`
3. Run test

 ```cmd
$ test.py tortoise_and_the_hare_wip2.md
Passed: "tortoise_and_the_hare_wip2.md"
```

We can now pass our changes along to the next writer, or announce it to the world!

<br>
<br>
<br>

# Conclusion

We've now seen ...