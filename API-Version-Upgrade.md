This demonstration component showcases the ability to deploy a new version of an API micro service whilst running the old as well.

This demo builds from the Bedazzled Python Quote App (https://github.com/pivotal-anz/Bedazzled-python-quote-app) used for the scaling demo.

Demo Steps:

1. Clone the repo (if not already on your system): https://github.com/pivotal-anz/Bedazzled-python-quote-app
2. Ensure the `manifest.yml` suits your demo (e.g. you might need to change the URL to suit your environment). If you make changes, remember to make complimentary changes to `blue-green-deploy.sh`
3. Do a `cf push` and then show the app by hitting the url with `/quote/emc` at the end
4. Go into the source of `bedazzled-python-quote-app.py` and add the following code block before the line `
port = os.getenv('PORT', '5000')`:
```
@app.route('/v2/quote/<company_symbol>')
def get_quote_v2(company_symbol):
    global quote_ret_val
    if len(quote_ret_val) == 0:
        go_get_quote(company_symbol)
        got_quote = 1


    #    tot = 0.00
    for i in range (0, 100000):
        tot = sqrt(i)
    #print tot
    return quote_ret_val + " New version 2 enriched_data"
```
3. Open 2 browser windows so you can see hitting the endpoint at both `/quote/emc` and `/v2/quote/emc` and hit refresh on them both - only the original will work at this stage
4. Do a blue/green deploy using `./blue-green-deploy.sh`
5. Refresh both windows from step #3 and show the original calls are respected and then the /v2 also comes online
6. Highlight the new text at the end showing this is output from the new version

Remember when you finish to tidy up your code for the next time (Git aficionados will just roll back their changes).