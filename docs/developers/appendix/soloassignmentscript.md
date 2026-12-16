# Solo Assignment Script
This is currently QID102, and where players choose whether they are playing solo, or with their team. 

```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container =
        question.getQuestionContainer();

    var developmentMode =
        Number(
            "${e://Field/__js_DevelopmentMode}"
        ) === 1;

    var existingStatus = String(
        "${e://Field/__js_CurveballStatus}"
    ).trim();

    var existingCurveballID = String(
        "${e://Field/__js_CurveballID}"
    ).trim();

    var statusElement =
        container.querySelector(
            "#simulationPreparationStatus"
        );

    var radios = Array.prototype.slice.call(
        container.querySelectorAll(
            "input[type='radio']"
        )
    );

    var curveballLibrary = null;
    var soloAssignment = null;

    /*
     * This script does not hide or show the shared Qualtrics
     * Next button. Use Force Response on the mode question.
     *
     * Disable only the Solo/Group choices while configuration
     * loads.
     */
    radios.forEach(function (radio) {
        radio.disabled = true;
    });

    if (radios.length !== 2) {
        showError(
            "The mode question must contain exactly two choices: " +
            "Solo and Group."
        );

        return;
    }

    updateStatus(
        "Loading simulation configuration…"
    );

    /*
     * Use the global loader so this page also works after a
     * resumed session or device change.
     */
    if (
        !window.MIGS ||
        typeof window.MIGS.loadConfiguration !==
            "function"
    ) {
        showError(
            "The global configuration loader is unavailable."
        );

        return;
    }

    window.MIGS.loadConfiguration({
        requireScores:
            false
    })
    .then(function (configuration) {
        curveballLibrary =
            configuration.curveballs;

        validateCurveballLibrary(
            curveballLibrary
        );

        initializeModeQuestion();
    })
    .catch(function (error) {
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
            "Choose Mode initialization error:",
            error
        );
    });


    function initializeModeQuestion() {
        radios.forEach(function (
            radio,
            index
        ) {
            radio.setAttribute(
                "data-mode-position",
                index + 1
            );

            radio.disabled = false;

            radio.addEventListener(
                "change",
                function () {
                    var position = Number(
                        this.getAttribute(
                            "data-mode-position"
                        )
                    );

                    try {
                        selectMode(
                            position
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
                            "The participation mode could not be saved: " +
                            error.message
                        );

                        console.error(
                            "Mode selection error:",
                            error
                        );
                    }
                }
            );
        });

        if (developmentMode) {
            updateStatus(
                "<strong>Development mode:</strong>" +
                "<br>Simulation configuration loaded." +
                "<br>Curveballs available: " +
                curveballLibrary.length +
                "<br>Select Solo or Group mode."
            );
        } else {
            updateStatus(
                "The simulation is ready. " +
                "Select Solo or Group mode."
            );
        }

        /*
         * Handle a choice restored by Qualtrics.
         */
        var restoredRadio = null;

        for (
            var index = 0;
            index < radios.length;
            index++
        ) {
            if (
                radios[
                    index
                ].checked
            ) {
                restoredRadio =
                    radios[
                        index
                    ];

                break;
            }
        }

        if (restoredRadio) {
            try {
                selectMode(
                    Number(
                        restoredRadio.getAttribute(
                            "data-mode-position"
                        )
                    )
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
                    "The restored participation mode could not be loaded: " +
                    error.message
                );

                console.error(
                    "Restored mode error:",
                    error
                );
            }
        }
    }


    function selectMode(position) {
        /*
         * Choice 1 = Solo mode.
         */
        if (position === 1) {
            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "GroupMode",
                    0
                );

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "TeamID",
                    "SOLO"
                );

            /*
             * Preserve a valid Solo assignment from an
             * earlier visit.
             */
            if (
                existingStatus ===
                    "AssignedSolo" &&
                existingCurveballID
            ) {
                var existingCurveball =
                    findCurveballByID(
                        existingCurveballID
                    );

                if (!existingCurveball) {
                    throw new Error(
                        "The saved CurveballID was not found: " +
                        existingCurveballID
                    );
                }

                /*
                 * Restore category in case the embedded field
                 * was not populated previously.
                 */
                Qualtrics.SurveyEngine
                    .setJSEmbeddedData(
                        "CurveballCategory",
                        existingCurveball
                            .category
                    );

                Qualtrics.SurveyEngine
                    .setJSEmbeddedData(
                        "CurveballError",
                        ""
                    );

                if (developmentMode) {
                    updateStatus(
                        "<strong>Solo mode restored.</strong>" +
                        "<br>Curveball ID: " +
                        escapeForDisplay(
                            existingCurveball
                                .curveballID
                        ) +
                        "<br>Category: " +
                        escapeForDisplay(
                            existingCurveball
                                .category
                        ) +
                        "<br>Title: " +
                        escapeForDisplay(
                            existingCurveball
                                .title
                        )
                    );
                } else {
                    updateStatus(
                        "Solo mode selected. " +
                        "The simulation is ready."
                    );
                }

                return;
            }

            /*
             * Create only one Solo assignment per page load.
             */
            if (!soloAssignment) {
                soloAssignment =
                    createSoloAssignment(
                        curveballLibrary
                    );
            }

            saveSoloAssignment(
                soloAssignment
            );

            return;
        }

        /*
         * Choice 2 = Group mode.
         *
         * The Team ID page will assign the single,
         * deterministic curveball.
         */
        if (position === 2) {
            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "GroupMode",
                    1
                );

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "CurveballStatus",
                    "AwaitingTeamID"
                );

            Qualtrics.SurveyEngine
                .setJSEmbeddedData(
                    "CurveballError",
                    ""
                );

            if (developmentMode) {
                updateStatus(
                    "<strong>Group mode selected.</strong>" +
                    "<br>Continue to enter your Team ID." +
                    "<br>One curveball will be assigned from all " +
                    curveballLibrary.length +
                    " available curveballs."
                );
            } else {
                updateStatus(
                    "Group mode selected. " +
                    "Continue to enter your Team ID."
                );
            }

            return;
        }

        showError(
            "No valid participation mode was detected."
        );
    }


    function createSoloAssignment(
        curveballs
    ) {
        var selectedCurveball =
            curveballs[
                randomIndex(
                    curveballs.length
                )
            ];

        return {
            teamSeed:
                Date.now() +
                "-" +
                randomIndex(
                    1000000
                ),

            curveball:
                selectedCurveball
        };
    }


    function saveSoloAssignment(
        assignment
    ) {
        if (
            !assignment ||
            !assignment.curveball ||
            !String(
                assignment.curveball
                    .curveballID || ""
            ).trim()
        ) {
            throw new Error(
                "The selected curveball is invalid."
            );
        }

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "TeamSeed",
                assignment.teamSeed
            );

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
                "AssignedSolo"
            );

        Qualtrics.SurveyEngine
            .setJSEmbeddedData(
                "CurveballError",
                ""
            );

        if (developmentMode) {
            updateStatus(
                "<strong>Solo curveball assigned.</strong>" +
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
                "Solo mode selected. " +
                "The simulation is ready."
            );
        }
    }


    function findCurveballByID(
        curveballID
    ) {
        for (
            var index = 0;
            index < curveballLibrary.length;
            index++
        ) {
            if (
                String(
                    curveballLibrary[
                        index
                    ].curveballID || ""
                ).trim() ===
                String(
                    curveballID || ""
                ).trim()
            ) {
                return curveballLibrary[
                    index
                ];
            }
        }

        return null;
    }


    /*
     * Validate one flat library of 15 curveballs.
     *
     * Update EXPECTED_CURVEBALL_COUNT in one place if the
     * library size changes later.
     */
    function validateCurveballLibrary(
        curveballs
    ) {
        var EXPECTED_CURVEBALL_COUNT =
            15;

        if (!Array.isArray(curveballs)) {
            throw new Error(
                "The curveball configuration is not an array."
            );
        }

        if (
            curveballs.length !==
            EXPECTED_CURVEBALL_COUNT
        ) {
            throw new Error(
                "The curveball library should contain exactly " +
                EXPECTED_CURVEBALL_COUNT +
                " active curveballs, but " +
                curveballs.length +
                " were found."
            );
        }

        var IDs = {};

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
                IDs[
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

            IDs[
                curveballID
            ] = true;
        });
    }


    function randomIndex(maximum) {
        if (
            !maximum ||
            maximum < 1
        ) {
            throw new Error(
                "The curveball library is empty."
            );
        }

        if (
            window.crypto &&
            window.crypto.getRandomValues
        ) {
            var values =
                new Uint32Array(1);

            window.crypto.getRandomValues(
                values
            );

            return values[0] %
                maximum;
        }

        return Math.floor(
            Math.random() *
            maximum
        );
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
