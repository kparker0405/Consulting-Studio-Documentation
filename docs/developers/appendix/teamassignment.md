# Team Curveball Assignment Script
This is currently QID1. This question asks students to type in their team number, and will determine which curveball they should be assigned based on that number. 

```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container =
        question.getQuestionContainer();

    /*
     * Development mode was loaded from content.json.
     */
    var developmentMode =
        Number(
            "${e://Field/__js_DevelopmentMode}"
        ) === 1;

    var groupMode =
        Number(
            "${e://Field/__js_GroupMode}"
        );

    var statusElement =
        container.querySelector(
            "#teamAssignmentStatus"
        );

    var teamInput =
        container.querySelector(
            "input[type='text'], " +
            "input[type='number']"
        );

    /*
     * This question should display only in Group mode.
     */
    if (groupMode !== 1) {
        showError(
            "The Team ID page was opened outside group mode."
        );

        return;
    }

    if (!teamInput) {
        showError(
            "The Team ID input could not be found."
        );

        return;
    }

    /*
     * Load the curveball library from sessionStorage.
     */
    var curveballLibrary;

    try {
        var cachedJSON =
            sessionStorage.getItem(
                "migsCurveballConfig"
            );

        if (!cachedJSON) {
            throw new Error(
                "The curveball configuration is not loaded. " +
                "Return to the configuration-refresh page and try again."
            );
        }

        curveballLibrary =
            JSON.parse(cachedJSON);

        validateCurveballLibrary(
            curveballLibrary
        );

    } catch (error) {
        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "CurveballStatus",
                "AssignmentError"
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "CurveballError",
                error.message
            );

        showError(
            "The curveball configuration could not be loaded: " +
            error.message
        );

        console.error(
            "Team assignment initialization error:",
            error
        );

        return;
    }

    /*
     * Do not allow progress until a valid Team ID has
     * generated one deterministic assignment.
     */
    question.hideNextButton();

    if (developmentMode) {
        updateStatus(
            "<strong>Development mode:</strong>" +
            "<br>Curveball configuration loaded from browser cache." +
            "<br>Curveballs available: " +
            curveballLibrary.length +
            "<br>Enter a Team ID from 1 through 100."
        );
    } else {
        updateStatus(
            "Enter your assigned Team ID."
        );
    }

    /*
     * Recalculate whenever the Team ID changes.
     */
    teamInput.addEventListener(
        "input",
        assignFromInput
    );

    teamInput.addEventListener(
        "change",
        assignFromInput
    );

    teamInput.addEventListener(
        "blur",
        assignFromInput
    );

    /*
     * Handle an answer restored by Qualtrics.
     */
    if (
        String(
            teamInput.value || ""
        ).trim() !== ""
    ) {
        assignFromInput();
    }


    function assignFromInput() {
        var rawValue = String(
            teamInput.value || ""
        ).trim();

        var teamNumber =
            Number(rawValue);

        if (
            !Number.isInteger(
                teamNumber
            ) ||
            teamNumber < 1 ||
            teamNumber > 100
        ) {
            question.hideNextButton();

            if (rawValue) {
                updateStatus(
                    "<strong>Enter a whole-number Team ID " +
                    "from 1 through 100.</strong>"
                );
            } else {
                updateStatus(
                    "Enter your assigned Team ID."
                );
            }

            return false;
        }

        try {
            var assignment =
                createGroupAssignment(
                    curveballLibrary,
                    teamNumber
                );

            /*
             * Save team identification.
             */
            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "GroupMode",
                    1
                );

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "TeamID",
                    teamNumber
                );

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "TeamSeed",
                    assignment.teamSeed
                );

            /*
             * Save the single assigned curveball.
             */
            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "CurveballID",
                    assignment.curveball
                        .curveballID
                );

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "CurveballCategory",
                    assignment.curveball
                        .category
                );

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "CurveballStatus",
                    "AssignedGroup"
                );

            /*
             * Clear any previous error.
             */
            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "CurveballError",
                    ""
                );

            if (developmentMode) {
                updateStatus(
                    "<strong>Group curveball assigned.</strong>" +
                    "<br>Team ID: " +
                    teamNumber +
                    "<br>Team seed: " +
                    assignment.teamSeed +
                    "<br>Curveball ID: " +
                    escapeForDisplay(
                        assignment.curveball
                            .curveballID
                    ) +
                    "<br>Category: " +
                    escapeForDisplay(
                        assignment.curveball
                            .category
                    ) +
                    "<br>Title: " +
                    escapeForDisplay(
                        assignment.curveball
                            .title
                    )
                );
            } else {
                updateStatus(
                    "<strong>Team ID accepted.</strong>" +
                    "<br>The simulation is ready."
                );
            }

            console.log(
                "Deterministic group assignment:",
                {
                    teamID:
                        teamNumber,

                    teamSeed:
                        assignment.teamSeed,

                    curveballID:
                        assignment.curveball
                            .curveballID,

                    category:
                        assignment.curveball
                            .category,

                    title:
                        assignment.curveball
                            .title
                }
            );

            question.showNextButton();

            return true;

        } catch (error) {
            question.hideNextButton();

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "CurveballStatus",
                    "AssignmentError"
                );

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "CurveballError",
                    error.message
                );

            showError(
                "The curveball could not be assigned: " +
                error.message
            );

            console.error(
                "Group assignment error:",
                error
            );

            return false;
        }
    }


    /*
     * Assign one curveball deterministically.
     *
     * Team IDs 1–16 receive records 1–16.
     * Team ID 17 starts again at record 1.
     *
     * Because the assignment uses the array order, keep the
     * curveball order in content.json stable after launch.
     */
    function createGroupAssignment(
        curveballs,
        teamNumber
    ) {
        var teamSeed =
            teamNumber - 1;

        var curveballIndex =
            teamSeed %
            curveballs.length;

        var selectedCurveball =
            curveballs[
                curveballIndex
            ];

        if (
            !selectedCurveball ||
            !String(
                selectedCurveball
                    .curveballID || ""
            ).trim()
        ) {
            throw new Error(
                "The deterministic curveball assignment is invalid."
            );
        }

        return {
            teamSeed:
                teamSeed,

            curveball:
                selectedCurveball
        };
    }


    /*
     * Validate one flat library of 16 curveballs.
     */
    function validateCurveballLibrary(
        curveballs
    ) {
        if (!Array.isArray(curveballs)) {
            throw new Error(
                "The curveball configuration is not an array."
            );
        }

        if (curveballs.length !== 15) {
            throw new Error(
                "The curveball library should contain exactly " +
                "15 active curveballs, but " +
                curveballs.length +
                " were found."
            );
        }

        var curveballIDs = {};

        curveballs.forEach(function (
            curveball,
            index
        ) {
            if (
                !curveball ||
                typeof curveball !==
                    "object"
            ) {
                throw new Error(
                    "Curveball record " +
                    (index + 1) +
                    " is invalid."
                );
            }

            var curveballID = String(
                curveball.curveballID || ""
            ).trim();

            var category = String(
                curveball.category || ""
            ).trim();

            var title = String(
                curveball.title || ""
            ).trim();

            var body = String(
                curveball.body || ""
            ).trim();

            if (!curveballID) {
                throw new Error(
                    "Curveball record " +
                    (index + 1) +
                    " is missing curveballID."
                );
            }

            if (
                curveballIDs[
                    curveballID
                ]
            ) {
                throw new Error(
                    "Duplicate CurveballID: " +
                    curveballID +
                    "."
                );
            }

            if (!category) {
                throw new Error(
                    curveballID +
                    " is missing category."
                );
            }

            if (!title) {
                throw new Error(
                    curveballID +
                    " is missing title."
                );
            }

            if (!body) {
                throw new Error(
                    curveballID +
                    " is missing body."
                );
            }

            curveballIDs[
                curveballID
            ] = true;
        });
    }


    function updateStatus(message) {
        if (statusElement) {
            statusElement.innerHTML =
                message;
        }
    }


    function showError(message) {
        var errorBox =
            statusElement;

        if (!errorBox) {
            errorBox =
                document.createElement(
                    "div"
                );

            errorBox.setAttribute(
                "role",
                "alert"
            );

            errorBox.style.padding =
                "10px";

            errorBox.style.marginBottom =
                "12px";

            errorBox.style.border =
                "2px solid #b32d2e";

            errorBox.style.background =
                "#fff0f0";

            container.insertBefore(
                errorBox,
                container.firstChild
            );
        }

        errorBox.innerHTML =
            "<strong>Simulation error</strong>" +
            "<br>" +
            escapeForDisplay(
                message
            ) +
            "<br>Please refresh the page. " +
            "If the issue continues, contact the " +
            "simulation administrator.";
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
