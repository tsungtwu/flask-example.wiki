# Intro to Flask


## Quick Start
>http://flask.pocoo.org/docs/0.12/quickstart/#routing 


## Install

~~~ python
pip install Flask
~~~


## Flask folder Structure

```
.
|──────app/
| |────__init__.py
| |────api/
| | |────__init__.py
| | |────cve/
| | |────tweet/
| |──────config.Development.cfg
| |──────config.Production.cfg
| |──────config.Testing.cfg
| |────model/
| |────util/
|──────run.py
|──────tests/
| |──────test_cve.py
| |──────test_twitter.py
| |──────testData/

```


## Flask Cinfiguration

Example

~~~ python
app = Flask(__name__)
app.config['DEBUG'] = True
~~~
### Configuring From Files

Example Usage

~~~ python
app = Flask(__name__, )
app.config.from_pyfile('application.cfg')
~~~

application.cfg example

~~~ python

#Flask settings
DEBUG = True  # True/False
SERVER_NAME = 'localhost:5000'
JSON_AS_ASCII = 'false'

#elasticsearch settings
ELASTICSEARCH_HOST = 'http://localhost'
ELASTICSEARCH_PORT = '9200'
~~~

## Builtin Configuration Values
The following configuration values are used internally by Flask:

* http://flask.pocoo.org/docs/0.10/config/#builtin-configuration-values


## Depoly
~~~

Using the simple app.run() from within Flask creates a single synchronous server on a single thread capable of serving only one client at a time. It is intended for use in controlled environments with low demand (i.e. development, debugging) for exactly this reason.

Spawning threads and managing them yourself is probably not going to get you very far either, because of the Python GIL.

That said, you do still have some good options. Gunicorn is a solid, easy-to-use WSGI server that will let you spawn multiple workers (separate processes, so no GIL worries), and even comes with asynchronous workers that will speed up your app (and make it more secure) with little to no work on your part (especially with Flask).

Still, even Gunicorn should probably not be directly publicly exposed. In production, it should be used behind a more robust HTTP server; nginx tends to go well with Gunicorn and Flask.
~~~
Reference
* [Flask + Gunicorn + Nginx 部署](http://www.cnblogs.com/Ray-liang/p/4837850.html)
* https://hostpresto.com/community/tutorials/deploy-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04/
* [Kickstarting Flask on Ubuntu - Setup and Deployment](https://realpython.com/blog/python/kickstarting-flask-on-ubuntu-setup-and-deployment/)
* http://koko.ntex.tw/wordpress/djangopython-deploy-django-on-ubuntu-install-gunicorn-nginx/
* https://hostpresto.com/community/tutorials/deploy-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04/

## Flask Full Tutorial:
* https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world
* **http://igordavydenko.com/talks/ua-pycon-2012.pdf**

## Flask Extension
### Concept 
[All about Flask Extension](  http://igordavydenko.com/talks/dneprpy-2/#slide-1)

> http://flask.pocoo.org/extensions/ 
* Flask Testing
>  http://pythonhosted.org/Flask-Testing/
> ES unit test example : https://github.com/pfig/flask-elasticsearch


## Reference
Offical Website

- [Flask](http://flask.pocoo.org/)
- [Flask Extension](http://flask.pocoo.org/extensions/)
- [Flask restplus](http://flask-restplus.readthedocs.io/en/stable/)

Tutorial

- [Flask Overview](https://www.slideshare.net/maxcnunes1/flask-python-16299282)
- [In Flask we trust](http://igordavydenko.com/talks/ua-pycon-2012.pdf)
- http://allynh.com/blog/
- http://radar.oreilly.com/2014/05/building-restful-apis-with-flask-in-pycharm.html 

