When you get the following error, it might be a CORS error.

<p><img width="500" alt="image" src="https://user-images.githubusercontent.com/24653555/154427178-5c3b0d15-6ef3-4e65-8b62-02812a9e7b27.png"></p>

Open your browser devtool with `F12`, check the `Network` section. If the latest token request with **`CORS error`** status, we can ensure that it's the `/oauth/token` api CORS error inside GitLab.

<p><img width="500" alt="image" src="https://user-images.githubusercontent.com/24653555/154426690-d5a98d22-e8e2-4dc9-b66c-ce4e436d64f9.png"></p>

And it's actually a common problem in GitLab.
* https://gitlab.com/gitlab-org/gitlab-foss/-/issues/19470
* https://gitlab.com/gitlab-org/gitlab/-/issues/300077

So our question has been transformed into **how to solve CORS?** 

We cannot change GitLab source code to add the `Access-Control-Allow-Origin: *` to `/oauth/token` response header, but can use Nginx as a reverse proxy for GitLab. (The other proxy services works the same way)

## CORS Solution with Nginx

Use `add_header` directive to server block of your Nginx GitLab configuration file.

```nginx
server {
   ...
   add_header Access-Control-Allow-Origin *;
   ...
}
```

Finally, run the following command to check syntax of your updated config file.

```bash
sudo nginx -t
```

Already done, it's so simple.

---

After resolving the CORS error, perform the Add Git Provider step again.