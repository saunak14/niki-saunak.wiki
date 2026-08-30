Welcome to the niki-saunak-frontend wiki!

#### [Domain and Certs](https://porkbun.com/account/ssl/nikisaunak.com)
#### [Set up for Server](https://codetv.dev/blog/deploy-nodejs-ssl-digitalocean)
#### [Droplet](https://cloud.digitalocean.com/droplets/564358476/graphs?i=975c64&period=hour&preserveScrollPosition=true)
#### Docker

[Image](https://hub.docker.com/repository/docker/nikitasreenath/nikisaunak/general)

[Run](https://docs.docker.com/engine/containers/start-containers-automatically/)

---
## API Reference

### Add words to custom Wordle using `POST /api/wordle/words`

```bash
# Add new words
curl -X POST https://nikisaunak.com/api/wordle/words \
  -H "Content-Type: application/json" \
  -d '{"words": ["saunak", "niki"]}'

# Response
{"added": ["saunak","niki"], "skipped": [], "reset": []}
```

```bash
# Put an existing added word back into circulation (set played_at back to NULL)
# To be used if a word was already played but you want to play it again in the future
curl -X POST https://nikisaunak.com/api/wordle/words \
  -H "Content-Type: application/json" \
  -d '{"words": ["saunak"], "mark_unused": true}'

# Response
{"added": [], "skipped": [], "reset": ["saunak"]}
```

- `added` — words that were new and got inserted into db
- `skipped` — attempted to insert these words that already existed in db, hence were not added again (Note that you can set mark_unused to true if you want to insert an existing word back into circulation to play it again. See below)
- `reset` — words that already existed and were put back into circulation
