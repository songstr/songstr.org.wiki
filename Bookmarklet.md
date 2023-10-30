```JavaScript
javascript:(function() {
    const originalFetch = window.fetch;
    window.fetch = async function(url, options) {
        const newOptions = { ...options };
        if (newOptions.method === 'PUT') {
            const event = {
                kind: 27235,
                created_at: Math.floor(Date.now() / 1000),
                tags: [['u', url]],
                content: ''
            }
            const signedEvent = await window.nostr.signEvent(event);
            var auth = `Nostr ${btoa(JSON.stringify(signedEvent))}`;
            newOptions.headers = {
                ...newOptions.headers,
                'authorization': auth
            };
        }
        return originalFetch.call(this, url, newOptions);
    };
    let uuid = window.location.search.match(/recording_mbids=([a-zA-Z0-9\-]+)/)[1];
    fetch(`https://nosdav.net/de7ecd1e2976a6adb2ffa5f4db81a7d812c8bb6698aa00dcf1e76adb55efd645/songstr/${uuid}.json`)
        .then(res => res.json())
        .then(data => {
            const ytLink = prompt('Enter YouTube link:');
            if(ytLink) {
                data.url = { ...data.url, "YouTube": ytLink };
                fetch(`https://nosdav.net/de7ecd1e2976a6adb2ffa5f4db81a7d812c8bb6698aa00dcf1e76adb55efd645/songstr/${uuid}.json`, {
                    method: 'PUT',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify(data)
                })
                .then(res => res.json())
                .then(result => {
                    console.log("Data updated successfully:", result);
                })
                .catch(err => {
                    console.error("Error updating data:", err);
                });
            }
        })
        .catch(err => {
            console.error("Error fetching initial data:", err);
        });
})();
```