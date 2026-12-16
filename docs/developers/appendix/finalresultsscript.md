```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container = question.getQuestionContainer();

    var status = container.querySelector(".profile-status");
    var profileElement = container.querySelector(".profile-results");
    var archetypeElement = container.querySelector(".archetype-results");
    var debugElement = container.querySelector(".archetype-debug");

    var developmentMode =
        Number("${e://Field/__js_DevelopmentMode}") === 1;

    var dimensions = [
        {
            key: "enterpriseImpact",
            title: "Enterprise Impact",
            description:
                "Business performance, revenue growth, market expansion, " +
                "and long-term viability."
        },
        {
            key: "criticalRigor",
            title: "Critical Rigor",
            description:
                "Evidence use, assumption testing, analytical validity, " +
                "and research depth."
        },
        {
            key: "strategicDecisiveness",
            title: "Strategic Decisiveness",
            description:
                "Clear commitments, priorities, ownership, and action " +
                "under ambiguity."
        },
        {
            key: "stakeholderTrust",
            title: "Stakeholder Trust",
            description:
                "Sponsor alignment, transparency, leadership confidence, " +
                "and executive communication."
        },
        {
            key: "resourcefulness",
            title: "Resourcefulness",
            description:
                "Effective use of learning partners, sponsors, teammates, " +
                "and external partners."
        }
    ];

    question.hideNextButton();

    /*
     * Read the result already calculated on the preceding page.
     * This display does not recalculate scores or archetypes.
     */
    try {
        if (!status || !profileElement || !archetypeElement) {
            throw new Error(
                "The question is missing its results display elements."
            );
        }

        var savedJSON = sessionStorage.getItem(
            "migsFinalArchetypeResults"
        );

        if (!savedJSON) {
            throw new Error(
                "The calculated result is missing. Return to the " +
                "final calculator and run it again."
            );
        }

        var result = JSON.parse(savedJSON);

        if (
            !result ||
            !result.scores ||
            !result.maximums ||
            !result.percentages
        ) {
            throw new Error(
                "The saved result is missing strategic-profile data."
            );
        }

        if (
            !window.MIGS ||
            typeof window.MIGS.loadConfiguration !== "function"
        ) {
            throw new Error(
                "The global configuration loader is unavailable."
            );
        }

        /*
         * Retrieve faculty narrative content.
         * The loader can restore configuration if its cache is missing.
         */
        window.MIGS.loadConfiguration({
            requireScores: false
        })
        .then(function (configuration) {
            var archetypes = configuration.archetypes;

            if (!Array.isArray(archetypes)) {
                throw new Error(
                    "The archetype content is unavailable."
                );
            }

            /*
             * Validate everything before displaying results.
             */
            var profile = dimensions.map(function (dimension) {
                var earned = readNumber(
                    result.scores[dimension.key],
                    dimension.title + " earned points"
                );

                var maximum = readNumber(
                    result.maximums[dimension.key],
                    dimension.title + " maximum"
                );

                var percentage = readNumber(
                    result.percentages[dimension.key],
                    dimension.title + " percentage"
                );

                if (
                    maximum <= 0 ||
                    earned < 0 ||
                    earned > maximum + 0.000001 ||
                    percentage < 0 ||
                    percentage > 100.000001
                ) {
                    throw new Error(
                        "Invalid profile values for " + dimension.title + "."
                    );
                }

                return {
                    key: dimension.key,
                    title: dimension.title,
                    description: dimension.description,
                    earned: earned,
                    maximum: maximum,
                    percentage: Math.min(100, percentage)
                };
            });

            var displayItems = getArchetypeDisplayItems(result);

            var narratives = displayItems.map(function (item) {
                var selected = archetypes.find(function (record) {
                    return (
                        record.active !== false &&
                        String(record.archetypeID || "").trim() === item.id
                    );
                });

                if (!selected) {
                    throw new Error(
                        "Archetype content not found: " + item.id
                    );
                }

                [
                    "title",
                    "philosophy",
                    "coreStrengths",
                    "inherentStrategicTradeoff",
                    "finalDebriefText"
                ].forEach(function (field) {
                    if (!String(selected[field] || "").trim()) {
                        throw new Error(
                            item.id + " is missing " + field + "."
                        );
                    }
                });

                return {
                    label: item.label,
                    content: selected
                };
            });

            profileElement.textContent = "";
            archetypeElement.textContent = "";

            profile.forEach(function (dimension, index) {
                profileElement.appendChild(
                    createDimensionDisplay(dimension, index)
                );
            });

            narratives.forEach(function (narrative) {
                archetypeElement.appendChild(
                    createArchetypeDisplay(
                        narrative.content,
                        narrative.label
                    )
                );
            });

            profileElement.hidden = false;

            status.textContent =
                "Your strategic profile and final debrief are ready.";

            if (debugElement && developmentMode) {
                debugElement.hidden = false;
                debugElement.style.whiteSpace = "pre-wrap";

                debugElement.textContent = [
                    "Development mode",
                    "Result type: " + result.type,
                    "Primary ID: " + (result.primaryID || "Joint result"),
                    "Secondary ID: " + (result.secondaryID || "None"),
                    "Joint IDs: " + (result.jointIDs || []).join(", "),
                    "Lead margin: " +
                        Number(result.leadMargin).toFixed(2) +
                        " percentage points"
                ].join("\n");
            }

            console.log("Final results displayed:", result);
            question.showNextButton();
        })
        .catch(showError);

    } catch (error) {
        showError(error);
    }


    /*
     * Select which faculty narratives to display.
     */
    function getArchetypeDisplayItems(result) {
        if (
            result.type === "clear" ||
            result.type === "unaligned"
        ) {
            if (!result.primaryID) {
                throw new Error(
                    "The result is missing its primary archetype."
                );
            }

            return [{
                id: result.primaryID,
                label: ""
            }];
        }

        if (result.type === "joint") {
            if (
                !Array.isArray(result.jointIDs) ||
                result.jointIDs.length < 2
            ) {
                throw new Error(
                    "The joint result is missing its leading approaches."
                );
            }

            return result.jointIDs.map(function (id) {
                return {
                    id: id,
                    label: "Joint approach"
                };
            });
        }

        if (result.type === "blended") {
            if (!result.primaryID) {
                throw new Error(
                    "The blended result is missing its primary approach."
                );
            }

            /*
             * Supports both the current single-secondary final
             * calculator and a future multiple-secondary version.
             */
            var secondaryIDs =
                Array.isArray(result.secondaryIDs) &&
                result.secondaryIDs.length
                    ? result.secondaryIDs
                    : result.secondaryID
                        ? [result.secondaryID]
                        : [];

            if (!secondaryIDs.length) {
                throw new Error(
                    "The blended result is missing its secondary approach."
                );
            }

            return [{
                id: result.primaryID,
                label: "Primary approach"
            }].concat(
                secondaryIDs.map(function (id) {
                    return {
                        id: id,
                        label: "Secondary approach"
                    };
                })
            );
        }

        throw new Error(
            "Unknown result type: " + result.type
        );
    }


    /*
     * Draw one continuum using the percentages already saved
     * by the calculator.
     */
    function createDimensionDisplay(dimension, index) {
        var item = document.createElement("section");
        item.className = "profile-dimension";

        var headingID =
            "profile-" + question.questionId + "-" + index;

        var descriptionID = headingID + "-description";

        var header = document.createElement("div");
        header.className = "profile-dimension-header";

        var heading = document.createElement("h3");
        heading.id = headingID;
        heading.textContent = dimension.title;

        var percentage = document.createElement("span");
        percentage.className = "profile-percentage";
        percentage.textContent =
            Math.round(dimension.percentage) + "%";

        header.appendChild(heading);
        header.appendChild(percentage);

        var description = document.createElement("p");
        description.id = descriptionID;
        description.className = "profile-description";
        description.textContent = dimension.description;

        var track = document.createElement("div");
        track.className = "profile-track";
        track.setAttribute("role", "meter");
        track.setAttribute("aria-labelledby", headingID);
        track.setAttribute("aria-describedby", descriptionID);
        track.setAttribute("aria-valuemin", "0");
        track.setAttribute("aria-valuemax", "100");
        track.setAttribute(
            "aria-valuenow",
            String(dimension.percentage)
        );
        track.setAttribute(
            "aria-valuetext",
            Math.round(dimension.percentage) +
            " percent; " +
            formatPoints(dimension.earned) +
            " of " +
            formatPoints(dimension.maximum) +
            " available points"
        );

        var fill = document.createElement("div");
        fill.className = "profile-fill";
        fill.style.width = dimension.percentage + "%";
        track.appendChild(fill);

        var scale = document.createElement("div");
        scale.className = "profile-scale";
        scale.setAttribute("aria-hidden", "true");

        ["0", "25", "50", "75", "100"].forEach(function (value) {
            var label = document.createElement("span");
            label.textContent = value;
            scale.appendChild(label);
        });

        var points = document.createElement("p");
        points.className = "profile-points";
        points.textContent =
            formatPoints(dimension.earned) +
            " of " +
            formatPoints(dimension.maximum) +
            " available points";

        item.appendChild(header);
        item.appendChild(description);
        item.appendChild(track);
        item.appendChild(scale);
        item.appendChild(points);

        return item;
    }


    /*
     * Display faculty-authored content without rewriting it.
     */
    function createArchetypeDisplay(record, label) {
        var section = document.createElement("section");
        section.className = "archetype-section";

        var title = document.createElement("h3");
        title.className = "archetype-title";
        title.textContent =
            label ? label + ": " + record.title : record.title;

        section.appendChild(title);

        addTextSection(
            section,
            "Philosophy",
            record.philosophy,
            "archetype-philosophy"
        );

        addTextSection(
            section,
            "Core strengths",
            record.coreStrengths,
            "archetype-core-strengths"
        );

        addTextSection(
            section,
            "Strategic tradeoff",
            record.inherentStrategicTradeoff,
            "archetype-strategic-tradeoff"
        );

        addTextSection(
            section,
            "Final debrief",
            record.finalDebriefText,
            "archetype-final-debrief"
        );

        return section;
    }


    function addTextSection(parent, label, text, className) {
        var heading = document.createElement("h4");
        heading.textContent = label;

        var paragraph = document.createElement("p");
        paragraph.className = className;
        paragraph.style.whiteSpace = "pre-line";
        paragraph.textContent = text;

        parent.appendChild(heading);
        parent.appendChild(paragraph);
    }


    function readNumber(value, label) {
        if (
            value === null ||
            value === undefined ||
            String(value).trim() === "" ||
            !isFinite(Number(value))
        ) {
            throw new Error(label + " is missing or invalid.");
        }

        return Number(value);
    }


    function formatPoints(value) {
        return String(Math.round(value * 100) / 100);
    }


    function showError(error) {
        if (profileElement) {
            profileElement.hidden = true;
        }

        if (archetypeElement) {
            archetypeElement.textContent = "";
        }

        if (status) {
            status.setAttribute("role", "alert");
            status.textContent =
                "Your results could not be displayed. " +
                "Please contact the simulation administrator.";

            if (developmentMode) {
                status.textContent += " " + error.message;
            }
        }

        console.error("Final results display error:", error);
        question.hideNextButton();
    }
});
```
