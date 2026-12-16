```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container = question.getQuestionContainer();

    /*
     * Change only this number between checkpoints:
     * After Level 1: 2
     * After Level 2: 3
     * After Level 3: 4
     */
    var nextLevel = 2;

    var apiBaseURL =
        "https://script.google.com/macros/s/" +
        "AKfycbx2kogIJb0sEWCkptDoS2pXEh76tDQTOPEsxt9cwVmbi_oM1dxcal4UCX0P51EFpP06OQ/exec";

    var developmentMode =
        Number("${e://Field/__js_DevelopmentMode}") === 1;

    var status = container.querySelector("#releaseStatus");
    var diagnostics = container.querySelector("#releaseDiagnostics");

    var timer = null;
    var pageActive = true;

    if (
        window.MIGS &&
        typeof window.MIGS.stopNextWatcher === "function"
    ) {
        window.MIGS.stopNextWatcher();
    }

    question.hideNextButton();

    if (diagnostics) {
        diagnostics.hidden = !developmentMode;
        diagnostics.style.whiteSpace = "pre-wrap";
    }

    setStatus(
        "Checking when Level " + nextLevel + " becomes available…"
    );

    /*
     * Check immediately. Schedule further checks only while locked.
     */
    checkRelease();

    Qualtrics.SurveyEngine.addOnUnload(function () {
        pageActive = false;
        window.clearTimeout(timer);
    });


    function checkRelease() {
        var url = new URL(apiBaseURL);

        url.searchParams.set("resource", "releases");
        url.searchParams.set("level", String(nextLevel));
        url.searchParams.set("_", String(Date.now()));

        fetch(url.toString(), {
            method: "GET",
            cache: "no-store",
            redirect: "follow"
        })
        .then(function (response) {
            if (!response.ok) {
                throw new Error(
                    "Release request returned HTTP " +
                    response.status + "."
                );
            }

            return response.json();
        })
        .then(function (data) {
            if (!pageActive) {
                return;
            }

            if (
                !data.success ||
                !Array.isArray(data.releases) ||
                data.releases.length !== 1
            ) {
                throw new Error(
                    data.error || "Expected one release record."
                );
            }

            var release = data.releases[0];

            if (
                Number(release.level) !== nextLevel ||
                typeof release.unlocked !== "boolean"
            ) {
                throw new Error(
                    "The release record has an invalid level or status."
                );
            }

            var unlockTime = new Date(release.unlockTimestamp);

            if (isNaN(unlockTime.getTime())) {
                throw new Error(
                    "The release timestamp is invalid."
                );
            }

            var allowed =
                developmentMode || release.unlocked;

            saveField("ReleaseChecked", 1);
            saveField("UnlockTimestamp", release.unlockTimestamp);
            saveField("Unlocked", allowed ? 1 : 0);

            if (allowed) {
                question.showNextButton();

                setStatus(
                    developmentMode
                        ? "Development mode: Level " + nextLevel +
                          " is available for testing. Select Next to continue."
                        : "Level " + nextLevel +
                          " is now available. Select Next to continue."
                );
            } else {
                question.hideNextButton();

                var formattedTime = new Intl.DateTimeFormat(
                    "en-US",
                    {
                        weekday: "long",
                        month: "long",
                        day: "numeric",
                        year: "numeric",
                        hour: "numeric",
                        minute: "2-digit",
                        timeZone: release.timezone || "America/Detroit",
                        timeZoneName: "short"
                    }
                ).format(unlockTime);

                setStatus(
                    "Level " + nextLevel + " is currently locked. " +
                    "It will become available " + formattedTime +
                    ". You may close this page and return later " +
                    "using your original team link."
                );

                timer = window.setTimeout(checkRelease, 30000);
            }

            if (diagnostics && developmentMode) {
                diagnostics.textContent = [
                    "Development-mode release diagnostic",
                    "Requested level: " + nextLevel,
                    "Sheet UnlockAt: " + release.unlockAt,
                    "Timezone: " + release.timezone,
                    "Unlock timestamp: " + release.unlockTimestamp,
                    "Google server time: " + data.serverNow,
                    "Scheduled release open: " +
                        (release.unlocked ? "Yes" : "No"),
                    "Development bypass: Yes"
                ].join("\n");
            }
        })
        .catch(function (error) {
            if (!pageActive) {
                return;
            }

            saveField("ReleaseChecked", 0);
            saveField("Unlocked", 0);

            question.hideNextButton();

            setStatus(
                "The release schedule could not be checked. " +
                "Please refresh this page or contact the " +
                "simulation administrator."
            );

            if (diagnostics && developmentMode) {
                diagnostics.textContent =
                    "Release-check error: " + error.message;
            }

            console.error("Release-check error:", error);
        });
    }


    function saveField(suffix, value) {
        Qualtrics.SurveyEngine.setJSEmbeddedData(
            "Level" + nextLevel + suffix,
            value
        );
    }

    function setStatus(message) {
        if (status) {
            status.textContent = message;
        }
    }
});

```
