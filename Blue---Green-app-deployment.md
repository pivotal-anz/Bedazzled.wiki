Blue / Green application deployment is as simple as pushing a newer version of an app, then updating the routing to the app.  Commands as follows;


// Push new app with --no-route
cf push bedazzled-python-quote-app-green.py -n bedazzled-python-quote-app-green --no-route --no-manifest

//Add routing 
cf map-route bedazzled-python-quote-app-green.py pcfdemo.info -n bedazzled-python-quote-app-green

//remove previous routing
cf unmap-route bedazzled-python-quote-app.py pcfdemo.info -n bedazzled-python-quote-app

//Delete ond app
cf d bedazzled-python-quote-app.py -f -r