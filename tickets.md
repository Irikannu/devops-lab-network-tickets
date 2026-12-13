# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom: Requests to `http://shop.clippy.test:8080` failed immediately with `curl: (6) Could not resolve host: shop.clippy.test`. The browser or client could not translate the service name before it could connect to the gateway.
- My hypothesis: The gateway and port 8080 were likely available, but the local name was absent from name resolution, which would make this a failure before the TCP and HTTP layers.
- Command that proved it, and what it showed: `curl -v http://shop.clippy.test:8080` stopped at name resolution. `getent hosts shop.clippy.test` returned nothing, while `getent hosts orders.clippy.test` returned `127.0.0.1 orders.clippy.test`. This showed that the name-resolution configuration, rather than the gateway or shop backend, was missing the hostname.
- Cause: `/etc/hosts` contained the orders, blog, reports, and admin names but omitted `shop.clippy.test`. The shop backend itself was running on port 9105, and the route was already correct.
- Fix: Added `127.0.0.1 shop.clippy.test` to the lab-managed block in `/etc/hosts`. After the edit, `getent hosts shop.clippy.test` resolved the name and `curl http://shop.clippy.test:8080` returned `shop: hello from the shop service`.

## blog.clippy.test

- Symptom: `http://blog.clippy.test:8080` returned a gateway 502-style body: `gateway: could not reach upstream 127.0.0.1:9112 ([Errno 111] Connection refused)`. This indicated that name resolution and the initial gateway connection were working, but forwarding to the configured backend failed.
- My hypothesis: The error message could identify an incorrect upstream port even though the blog process might be healthy on a neighboring port.
- Command that proved it, and what it showed: I compared `grep -A3 '[blog.clippy.test]' /etc/clippy-lab/routes.conf` with `sudo ss -ltnp`. The route sent traffic to port 9112, while the listening `python3` process for the blog backend was on port 9102. No process was listening on 9112.
- Cause: A typo in the blog upstream port in `routes.conf` caused the gateway to attempt a connection to `127.0.0.1:9112`, where no service existed. The blog backend itself was healthy on `127.0.0.1:9102`.
- Fix: Changed the blog upstream in `/etc/clippy-lab/routes.conf` from `127.0.0.1:9112` to `127.0.0.1:9102`. The gateway reads this file for every request, so no gateway restart was required. A subsequent request returned `blog: hello from the blog service`.

## reports.clippy.test

- Symptom: Through the gateway, the reports request returned `504` after roughly two seconds. It appeared slow or unavailable to the user even though the reports service was designed to take about four seconds.
- My hypothesis: The backend might be broken, or the gateway might be configured with too short a timeout. Testing the backend directly would separate a slow application from a gateway failure.
- Command that proved it, and what it showed: `time curl -s -o /dev/null -w '%{http_code}\n' http://reports.clippy.test:8080` returned `504` in about 2.27 seconds. `time curl -s http://127.0.0.1:9103` returned `reports: hello from the reports service` in about 4.04 seconds. This proved the backend was functioning and only exceeded the gateway's patience.
- Cause: The reports route pointed to the correct backend at `127.0.0.1:9103`, but `timeout = 2` told the gateway to stop waiting before the normal four-second response completed.
- Fix (now): Changed `timeout = 2` to `timeout = 8` in the reports block of `/etc/clippy-lab/routes.conf`. Eight seconds provides a reasonable margin above the approximately four-second response. The timed gateway request then returned `200` with the reports page.
- Better long-term fix: Investigate and reduce the report's slow work, such as optimizing a database query or expensive computation, then cache or precompute stable report data. An asynchronous job with a status/poll or download workflow could return promptly to the user instead of holding an HTTP request open for four seconds.

## admin.clippy.test

- Symptom: `http://admin.clippy.test:8080` returned `gateway: could not reach upstream 127.0.0.2:9104 ([Errno 111] Connection refused)`. The gateway could resolve the name and reach port 8080, but it could not open the configured backend address.
- My hypothesis: This might resemble the wrong-port blog failure, but the error could instead reveal that the gateway and backend disagree on the loopback address.
- Command that proved it, and what it showed: `sudo ss -ltnp | grep 9104` showed the admin backend listening on `127.0.0.1:9104`. `grep -A3 '[admin.clippy.test]' /etc/clippy-lab/routes.conf` showed that the route used `127.0.0.2:9104`. Both used the correct port, but the route and listener used different loopback addresses.
- Cause: The admin route contained `127.0.0.2`, which is a valid but different loopback address from the listener's `127.0.0.1`. A connection to `127.0.0.2:9104` had no listening process, so it was refused.
- Fix: Changed the admin upstream to `127.0.0.1:9104`, matching the backend listener exactly. The port remained the same and the request then returned `admin: hello from the admin service`.
- Why not `0.0.0.0`: Binding the admin backend to `0.0.0.0` would expose it on every network interface, including interfaces reachable by other machines. That unnecessarily enlarges the attack surface. Keeping the service on loopback and correcting the gateway route limits access to the local machine, which is the safest fix for this lab and for a local administration interface.
