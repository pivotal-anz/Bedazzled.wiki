This demonstration component showcases the ability to deploy a new version of an API micro service whilst running the old as well.

This demo builds from the Bedazzled Python Quote App used for the scaling demo.

Demo Steps

1. Clone the repo:
2. Ensure the `manifest.yml` suits your demo (e.g. you might want a static URL)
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
