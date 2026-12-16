# Configuration Script
This is currently QID115. 
```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container =
        question.getQuestionContainer();

    var scoresFileURL =
        "https://umich.qualtrics.com/ControlPanel/File.php?F=F_8jLERx26iUqbgW1";

    var contentFileURL =
        "https://umich.qualtrics.com/ControlPanel/File.php?F=F_0jaTnAqMW01bzpg";

    var statusElement =
        container.querySelector(
            "#configurationRefreshStatus"
        );

    keepNextVisible();

    updateStatus(
        "Loading simulation configuration…"
    );

    Promise.all([
        fetchJSON(
            scoresFileURL,
            "scoring configuration"
        ),

        fetchJSON(
            contentFileURL,
            "simulation content"
        )
    ])
    .then(function (results) {
        var scoresData =
            results[0];

        var contentData =
            results[1];

        validateScores(
            scoresData
        );

        validateContent(
            contentData
        );

        validateScoreContentMatch(
            scoresData,
            contentData
        );

        var developmentMode =
            readDevelopmentMode(
                contentData
            );

        var scoresVersion = String(
            scoresData.version || ""
        ).trim();

        var contentVersion = String(
            contentData.version || ""
        ).trim();

        sessionStorage.setItem(
            "migsScoreConfig",
            JSON.stringify(
                scoresData.scoresByQID
            )
        );

        sessionStorage.setItem(
            "migsScoreConfigVersion",
            scoresVersion
        );

        sessionStorage.setItem(
            "migsScoreConfigLoaded",
            "1"
        );

        sessionStorage.setItem(
            "migsCurveballConfig",
            JSON.stringify(
                contentData.curveballs
            )
        );

        sessionStorage.setItem(
            "migsArchetypeConfig",
            JSON.stringify(
                contentData.archetypes
            )
        );

        sessionStorage.setItem(
            "migsNodeContent",
            JSON.stringify(
                contentData.nodesByQID
            )
        );

        sessionStorage.setItem(
            "migsContentVersion",
            contentVersion
        );

        sessionStorage.setItem(
            "migsDevelopmentMode",
            developmentMode
                ? "1"
                : "0"
        );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "ScoringConfigLoaded",
                1
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "ScoringConfigVersion",
                scoresVersion
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "ContentConfigLoaded",
                1
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "ContentConfigVersion",
                contentVersion
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "DevelopmentMode",
                developmentMode
                    ? 1
                    : 0
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "SettingsLoaded",
                1
            );

        if (developmentMode) {
            updateStatus(
                "<strong>Development mode: configuration refreshed.</strong>" +
                "<br>Scores version: " +
                escapeForDisplay(
                    scoresVersion ||
                    "Not specified"
                ) +
                "<br>Content version: " +
                escapeForDisplay(
                    contentVersion ||
                    "Not specified"
                ) +
                "<br>Scored questions: " +
                Object.keys(
                    scoresData.scoresByQID
                ).length +
                "<br>Node content records: " +
                Object.keys(
                    contentData.nodesByQID
                ).length +
                "<br>Curveballs: " +
                contentData.curveballs.length +
                "<br>Archetypes: " +
                contentData.archetypes.length
            );
        } else {
            updateStatus(
                "<strong>This stage of the simulation is ready.</strong>"
            );
        }

        showNext();
    })
    .catch(function (error) {
        clearCachedConfiguration();

        sessionStorage.setItem(
            "migsScoreConfigLoaded",
            "0"
        );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "ScoringConfigLoaded",
                0
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "ContentConfigLoaded",
                0
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "SettingsLoaded",
                0
            );

        updateStatus(
            "<strong>This stage of the simulation could not be prepared.</strong>" +
            "<br>" +
            escapeForDisplay(
                error.message
            ) +
            "<br>Please contact the simulation administrator."
        );

        console.error(
            "Configuration refresh error:",
            error
        );

        showNext();
    });


    function keepNextVisible() {
        if (
            window.MIGS &&
            typeof window.MIGS.keepNextVisible ===
                "function"
        ) {
            window.MIGS
                .keepNextVisible(
                    question
                );
        } else {
            showNext();
        }
    }


    function showNext() {
        if (
            window.MIGS &&
            typeof window.MIGS.showNextButton ===
                "function"
        ) {
            window.MIGS
                .showNextButton(
                    question
                );
        } else {
            question.showNextButton();
        }
    }


    function clearCachedConfiguration() {
        [
            "migsScoreConfig",
            "migsScoreConfigVersion",
            "migsNodeContent",
            "migsCurveballConfig",
            "migsArchetypeConfig",
            "migsContentVersion",
            "migsDevelopmentMode"
        ].forEach(function (
            key
        ) {
            sessionStorage.removeItem(
                key
            );
        });
    }


    function fetchJSON(
        url,
        description
    ) {
        return fetch(
            url,
            {
                method:
                    "GET",

                cache:
                    "no-store",

                redirect:
                    "follow"
            }
        )
        .then(function (response) {
            if (!response.ok) {
                throw new Error(
                    description +
                    " returned HTTP " +
                    response.status +
                    "."
                );
            }

            return response.json();
        });
    }


    function validateScores(data) {
        if (
            !data ||
            !data.scoresByQID ||
            typeof data.scoresByQID !==
                "object" ||
            Array.isArray(
                data.scoresByQID
            )
        ) {
            throw new Error(
                "scores.json does not contain scoresByQID."
            );
        }

        var qids =
            Object.keys(
                data.scoresByQID
            );

        if (!qids.length) {
            throw new Error(
                "scores.json contains no scored questions."
            );
        }

        qids.forEach(function (qid) {
            var choices =
                data.scoresByQID[qid];

            for (
                var position = 1;
                position <= 5;
                position++
            ) {
                if (
                    !choices ||
                    !choices[
                        String(position)
                    ]
                ) {
                    throw new Error(
                        qid +
                        " is missing ChoicePosition " +
                        position +
                        "."
                    );
                }
            }

            var nodeKey = String(
                choices["1"].nodeKey || ""
            ).trim();

            if (!nodeKey) {
                throw new Error(
                    qid +
                    " is missing NodeKey."
                );
            }
        });
    }


    function validateContent(data) {
        if (
            !data ||
            !data.settings ||
            !Array.isArray(
                data.curveballs
            ) ||
            !Array.isArray(
                data.archetypes
            ) ||
            !data.nodesByQID
        ) {
            throw new Error(
                "content.json is missing required configuration."
            );
        }

        if (
            data.curveballs.length !== 15
        ) {
            throw new Error(
                "Expected 15 curveballs but found " +
                data.curveballs.length +
                "."
            );
        }

        if (
            data.archetypes.length !== 5
        ) {
            throw new Error(
                "Expected 5 archetypes but found " +
                data.archetypes.length +
                "."
            );
        }
    }


    function validateScoreContentMatch(
        scoresData,
        contentData
    ) {
        var missingQIDs =
            Object.keys(
                scoresData.scoresByQID
            )
            .filter(function (qid) {
                return !contentData
                    .nodesByQID[qid];
            });

        if (missingQIDs.length) {
            throw new Error(
                "Question content is missing for: " +
                missingQIDs.join(", ")
            );
        }
    }


    function readDevelopmentMode(data) {
        var value =
            data.settings
                .developmentMode;

        if (value === true) {
            return true;
        }

        return [
            "true",
            "1",
            "yes",
            "y",
            "on"
        ].indexOf(
            String(value || "")
                .trim()
                .toLowerCase()
        ) !== -1;
    }


    function updateStatus(message) {
        if (statusElement) {
            statusElement.innerHTML =
                message;
        }
    }


    function escapeForDisplay(value) {
        return String(value || "")
            .replace(/&/g, "&amp;")
            .replace(/</g, "&lt;")
            .replace(/>/g, "&gt;")
            .replace(/"/g, "&quot;")
            .replace(/'/g, "&#039;");
    }
});
```
