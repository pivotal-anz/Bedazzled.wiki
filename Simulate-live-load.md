Locust is the tool that is used in the demo to simulate high volume work loads.  Locust can be configured to start one or many (up to thousands) of client that make REST calls to a specified set of URLs. it is thus a convinient way of creating and managing consumption work loads against the trader client.

More information about Locust can be found here: [http://locust.io/]

To use it as part of the Ultimate Demo, follow these steps:

1. Install Locust on your demo client machine:
    See:  http://docs.locust.io/en/latest/installation.html

2. Prepare a configuration script `test.py`:

    ```
    See:  http://docs.locust.io/en/latest/installation.html

    from locust import HttpLocust, TaskSet, task
    class UserBehavior(TaskSet):
        def on_start(self):
            """ on_start is called when a Locust start before any task is scheduled """

        @task(1)
        def index(self):
            self.client.get("/")

    class WebsiteUser(HttpLocust):
        task_set = UserBehavior
        min_wait=2000
        max_wait=3000
    ```
    Save the file in a directory where you are to run Locust from.

3. Run Locust in a console window:

   From a console window run Locust with the following command and parameters;
     `locust -f <CONFIG FILE NAME> --host=<REST API URL>`

     `e.g. locust -f test.py --host=http://cf-demo-jack.cfapps.io`

4. Log into your local Locust (that you just started) with your browser:

      `http://127.0.0.1:8089`

![](/Users/jacquesmalan/Desktop/sk1.png )

5. Set the number of clients and the start rate of the clients and press go.

Voila, Locust will then spin up the test clients and the transaction flow will start...