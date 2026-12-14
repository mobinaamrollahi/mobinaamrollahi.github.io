## Beyond Research

Outside the lab, when I'm not <a id="running-link" href="https://www.strava.com/activities/20636631278">running</a>, you'll find me painting, [reading](https://www.goodreads.com/user/show/169312889-mobina-amrollahi), or [making toy robots](/toy-robots/).

<dialog id="strava-dialog" class="strava-dialog" aria-label="Strava activity">
  <button type="button" class="strava-dialog-close" aria-label="Close">&times;</button>
  <div class="strava-embed-placeholder" data-embed-type="activity" data-embed-id="20636631278" data-style="standard" data-from-embed="false" data-token="w2lPLcNgpKqFsMzyCO4JOK9m9d__l5PDxlDfpJVAMq8"></div>
</dialog>

<script>
  // Clicking "running" opens the Strava activity in a pop-up; the Strava script
  // loads on first click. Without <dialog> support, the link opens Strava instead.
  (function () {
    var link = document.getElementById('running-link');
    var dialog = document.getElementById('strava-dialog');
    if (!link || !dialog || typeof dialog.showModal !== 'function') return;
    var loaded = false;
    link.addEventListener('click', function (event) {
      event.preventDefault();
      dialog.showModal();
      if (!loaded) {
        loaded = true;
        var script = document.createElement('script');
        script.src = 'https://strava-embeds.com/embed.js';
        document.body.appendChild(script);
      }
    });
    dialog.addEventListener('click', function (event) {
      if (event.target === dialog || event.target.classList.contains('strava-dialog-close')) dialog.close();
    });
  })();
</script>
