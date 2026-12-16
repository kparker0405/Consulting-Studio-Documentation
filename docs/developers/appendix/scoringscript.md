# Scoring Script
This script appears in each scored question throughout the simulation. 

|Step| Purpose|
|---|---|
|Identify the QID| Matches the question to its score and narrative text in JSON|
|Read saved totals| Establishes the starting scores for this page|
|Load configuration| Uses the existing ```windows.MIGS.loadConfiguration()``` |
|Validate the configuration| Confirms five choices, consistent NodeKeys, and scores within 1-5|
|Insert title/body| Displays content from content.json -> nodesbyQID|
|Record selection| Saves recap text and calculates the five cumulative totals for each dimension|
|Update the ledger| Records the NodeKey in ScoredNodes to prevent duplicate scoring|
|Show diagnostics| Displays scores only in development mode|

Then we also have code that operates the accordion and tabs features. 

```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container = question.getQuestionContainer();

    // 1. Identify this question and its display elements.
    var qid = String(
        question.questionId || container.id || ""
    ).trim();

    var titleElement = container.querySelector(".score-title");
    var bodyElement = container.querySelector(".score-body");

    var radios = Array.prototype.slice.call(
        container.querySelectorAll("input[type='radio']")
    );

    var developmentMode =
        Number("${e://Field/__js_DevelopmentMode}") === 1;

    // 2. Read the scores and ledger saved before this page loaded.
    var ledger = String(
        "${e://Field/__js_ScoredNodes}"
    ).trim();

    var baseScores = {
        enterpriseImpact:
            Number("${e://Field/__js_EnterpriseImpactScore}") || 0,
        criticalRigor:
            Number("${e://Field/__js_CriticalRigorScore}") || 0,
        strategicDecisiveness:
            Number("${e://Field/__js_StrategicDecisivenessScore}") || 0,
        stakeholderTrust:
            Number("${e://Field/__js_StakeholderTrustScore}") || 0,
        resourcefulness:
            Number("${e://Field/__js_ResourcefulnessScore}") || 0
    };

    var fields = {
        enterpriseImpact: "EnterpriseImpactScore",
        criticalRigor: "CriticalRigorScore",
        strategicDecisiveness: "StrategicDecisivenessScore",
        stakeholderTrust: "StakeholderTrustScore",
        resourcefulness: "ResourcefulnessScore"
    };

    var labels = {
        enterpriseImpact: "Enterprise Impact",
        criticalRigor: "Critical Rigor",
        strategicDecisiveness: "Strategic Decisiveness",
        stakeholderTrust: "Stakeholder Trust",
        resourcefulness: "Resourcefulness"
    };

    var dimensions = Object.keys(fields);
    var statusBox = null;

    if (developmentMode) {
        statusBox = createStatusBox("status");
        statusBox.textContent = "Loading configuration for " + qid + "…";
    }

    /*
     * Stop any old global watcher that would override
     * this question's loading/error state.
     */
    if (
        window.MIGS &&
        typeof window.MIGS.stopNextWatcher === "function"
    ) {
        window.MIGS.stopNextWatcher();
    }

    question.hideNextButton();

    radios.forEach(function (radio) {
        radio.disabled = true;
    });

    // 3. Load configuration through the existing global loader.
    if (
        !window.MIGS ||
        typeof window.MIGS.loadConfiguration !== "function"
    ) {
        showError("The global configuration loader is unavailable.");
        return;
    }

    window.MIGS.loadConfiguration({
        requireScores: true
    })
    .then(function (configuration) {
        var scoreMap = configuration.scoresByQID
            ? configuration.scoresByQID[qid]
            : null;

        var content = configuration.nodesByQID
            ? configuration.nodesByQID[qid]
            : null;

        // 4. Validate the question, narrative, and scoring records.
        if (!scoreMap || !content) {
            throw new Error(
                "Scores or question content are missing for " + qid + "."
            );
        }

        if (radios.length !== 5) {
            throw new Error(
                qid + " must display exactly five radio choices."
            );
        }

        if (!titleElement || !bodyElement) {
            throw new Error(
                "The question needs .score-title and .score-body elements."
            );
        }

        var nodeKey = String(
            scoreMap["1"] ? scoreMap["1"].nodeKey || "" : ""
        ).trim();

        if (!nodeKey) {
            throw new Error(qid + " is missing NodeKey.");
        }

        for (var position = 1; position <= 5; position++) {
            var choice = scoreMap[String(position)];

            if (!choice) {
                throw new Error(
                    qid + " is missing ChoicePosition " + position + "."
                );
            }

            if (String(choice.nodeKey || "").trim() !== nodeKey) {
                throw new Error(
                    qid + " contains inconsistent NodeKeys."
                );
            }

            dimensions.forEach(function (key) {
                var rawValue = choice[key];
                var value = Number(rawValue);

                if (
                    rawValue === null ||
                    rawValue === undefined ||
                    String(rawValue).trim() === "" ||
                    !isFinite(value) ||
                    value < 1 ||
                    value > 5
                ) {
                    throw new Error(
                        qid + ", choice " + position + ": " +
                        labels[key] + " must be within 1–5."
                    );
                }
            });
        }

        var title = String(content.title || "").trim();
        var body = String(content.body || "").trim();

        if (!title) {
            throw new Error(qid + " is missing its title.");
        }

        // 5. Insert narrative content. A blank body is permitted.
        titleElement.textContent = title;
        bodyElement.textContent = body;

        var token = "|" + nodeKey + "|";
        var previouslyScored = ledger.indexOf(token) !== -1;

        /*
         * Previously scored questions are read-only.
         * This avoids changing the answer/recap without
         * updating its already-saved score contribution.
         */
        if (previouslyScored) {
            if (statusBox) {
                statusBox.textContent =
                    "Node " + nodeKey +
                    " was already scored. Totals were not changed.";
            }

            question.showNextButton();
            return;
        }

        // 6. Save recap information and recalculate cumulative scores.
        function scoreChoice(position) {
            var selected = scoreMap[String(position)];
            var choiceText = getChoiceText(radios[position - 1]);
            var totals = {};

            dimensions.forEach(function (key) {
                totals[key] =
                    baseScores[key] + Number(selected[key]);
            });

            saveField("Recap_" + qid + "_Body", body);
            saveField("Recap_" + qid + "_Choice", choiceText);

            dimensions.forEach(function (key) {
                saveField(fields[key], totals[key]);
            });

            // 7. Add the node to the ledger once.
            if (ledger.indexOf(token) === -1) {
                ledger += token;
                saveField("ScoredNodes", ledger);
            }

            /*
             * Every selection is calculated from baseScores.
             * Changing answers on this page does not repeatedly
             * add points.
             */
            if (statusBox) {
                var lines = [
                    "Node scored successfully.",
                    "QID: " + qid,
                    "Node: " + nodeKey,
                    "Choice: " + choiceText
                ];

                dimensions.forEach(function (key) {
                    lines.push(labels[key] + ": " + totals[key]);
                });

                statusBox.textContent = lines.join("\n");
            }
        }

        radios.forEach(function (radio, index) {
            radio.disabled = false;

            radio.addEventListener("change", function () {
                try {
                    scoreChoice(index + 1);
                    question.showNextButton();
                } catch (error) {
                    showError(error.message);
                }
            });
        });

        // Handle a selected answer restored by Qualtrics.
        var restoredIndex = radios.findIndex(function (radio) {
            return radio.checked;
        });

        if (restoredIndex !== -1) {
            scoreChoice(restoredIndex + 1);
        } else if (statusBox) {
            statusBox.textContent =
                "Configuration loaded.\nQID: " + qid +
                "\nNode: " + nodeKey +
                "\nWaiting for a selection.";
        }

        /*
         * Force Response in Qualtrics requires an answer.
         * Next becomes available only after configuration loads.
         */
        question.showNextButton();
    })
    .catch(function (error) {
        showError(error.message);
    });


    // Helpers used by the scoring workflow.
    function saveField(name, value) {
        Qualtrics.SurveyEngine.setJSEmbeddedData(name, value);
    }

    function getChoiceText(radio) {
        var label = radio.labels && radio.labels.length
            ? radio.labels[0]
            : radio.closest("label");

        if (!label) {
            var wrapper = radio.closest(".Selection, .Choice, li");

            label = wrapper
                ? wrapper.querySelector("label") || wrapper
                : null;
        }

        return String(
            label ? label.textContent : radio.value || ""
        ).replace(/\s+/g, " ").trim();
    }

    function createStatusBox(role) {
        var box = document.createElement("div");

        box.setAttribute("role", role);
        box.setAttribute("aria-live", "polite");
        box.style.padding = "12px";
        box.style.marginBottom = "12px";
        box.style.border = "2px solid #00274c";
        box.style.background = "#f4f7f9";
        box.style.whiteSpace = "pre-wrap";

        container.insertBefore(box, container.firstChild);

        return box;
    }

    function showError(message) {
        question.hideNextButton();

        if (!statusBox) {
            statusBox = createStatusBox("alert");
        }

        statusBox.setAttribute("role", "alert");
        statusBox.style.borderColor = "#b32d2e";

        statusBox.textContent =
            "Simulation error: " + message +
            "\nPlease refresh the page or contact the administrator.";

        console.error("Scoring error for " + qid + ":", message);
    }
});

Qualtrics.SurveyEngine.addOnReady(function () {
    var container = this.getQuestionContainer();

    /*
     * Find an element by ID within this question.
     * Avoids depending on global document IDs.
     */
    function findByID(id) {
        var elements = container.querySelectorAll("[id]");

        for (var i = 0; i < elements.length; i++) {
            if (elements[i].id === id) {
                return elements[i];
            }
        }

        return null;
    }


    /* =====================================================
       ACCORDIONS
       ===================================================== */

    var triggers = container.querySelectorAll(
        ".accordion > a[aria-controls]"
    );

    Array.prototype.forEach.call(
        triggers,
        function (trigger) {
            var content = findByID(
                trigger.getAttribute("aria-controls")
            );

            if (!content) {
                console.warn(
                    "Accordion content not found:",
                    trigger.getAttribute("aria-controls")
                );
                return;
            }

            function setOpen(open) {
                trigger.setAttribute(
                    "aria-expanded",
                    open ? "true" : "false"
                );

                content.hidden = !open;
                content.classList.toggle("active", open);
            }

            function toggle() {
                setOpen(
                    trigger.getAttribute("aria-expanded") !== "true"
                );
            }

            // Synchronize the initial display with aria-expanded.
            setOpen(
                trigger.getAttribute("aria-expanded") === "true"
            );

            trigger.addEventListener("click", function (event) {
                event.preventDefault();
                toggle();
            });

            /*
             * Anchors already support Enter.
             * Add Space behavior because this anchor acts as a button.
             */
            trigger.addEventListener("keydown", function (event) {
                if (event.key === " " || event.key === "Spacebar") {
                    event.preventDefault();
                    toggle();
                }
            });
        }
    );


    /* =====================================================
       LEVEL RECAP TABS
       ===================================================== */

    var recapGroups = container.querySelectorAll(".level-recap");

    Array.prototype.forEach.call(
        recapGroups,
        function (group) {
            var tabs = Array.prototype.slice.call(
                group.querySelectorAll(".level-tab")
            );

            if (!tabs.length) {
                return;
            }

            /*
             * Match each tab to its aria-controls target,
             * rather than assuming panels have the same order.
             */
            var panels = tabs.map(function (tab) {
                return findByID(
                    tab.getAttribute("aria-controls")
                );
            });

            if (panels.some(function (panel) {
                return !panel || !group.contains(panel);
            })) {
                console.warn(
                    "A recap tab is missing its matching panel."
                );
                return;
            }

            function activateTab(activeIndex, moveFocus) {
                tabs.forEach(function (tab, index) {
                    var active = index === activeIndex;

                    tab.classList.toggle("active", active);
                    tab.setAttribute(
                        "aria-selected",
                        active ? "true" : "false"
                    );
                    tab.setAttribute(
                        "tabindex",
                        active ? "0" : "-1"
                    );

                    panels[index].classList.toggle(
                        "active",
                        active
                    );
                    panels[index].hidden = !active;
                });

                if (moveFocus) {
                    tabs[activeIndex].focus();
                }
            }

            tabs.forEach(function (tab, index) {
                tab.setAttribute("type", "button");

                tab.addEventListener("click", function () {
                    activateTab(index, false);
                });

                tab.addEventListener("keydown", function (event) {
                    var nextIndex;

                    switch (event.key) {
                        case "ArrowRight":
                            nextIndex = (index + 1) % tabs.length;
                            break;

                        case "ArrowLeft":
                            nextIndex =
                                (index - 1 + tabs.length) % tabs.length;
                            break;

                        case "Home":
                            nextIndex = 0;
                            break;

                        case "End":
                            nextIndex = tabs.length - 1;
                            break;

                        default:
                            return;
                    }

                    event.preventDefault();
                    activateTab(nextIndex, true);
                });
            });

            var initialIndex = tabs.findIndex(function (tab) {
                return tab.getAttribute("aria-selected") === "true";
            });

            activateTab(
                initialIndex === -1 ? 0 : initialIndex,
                false
            );
        }
    );
});

```
