```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container = question.getQuestionContainer();

    var status = container.querySelector(
        "#outcomeCalculationStatus"
    );

    var developmentMode =
        Number("${e://Field/__js_DevelopmentMode}") === 1;

    var ledger = String(
        "${e://Field/__js_ScoredNodes}"
    ).trim();

    var rawScores = {
        enterpriseImpact:
            "${e://Field/__js_EnterpriseImpactScore}",
        criticalRigor:
            "${e://Field/__js_CriticalRigorScore}",
        strategicDecisiveness:
            "${e://Field/__js_StrategicDecisivenessScore}",
        stakeholderTrust:
            "${e://Field/__js_StakeholderTrustScore}",
        resourcefulness:
            "${e://Field/__js_ResourcefulnessScore}"
    };

    var labels = {
        enterpriseImpact: "Enterprise Impact",
        criticalRigor: "Critical Rigor",
        strategicDecisiveness: "Strategic Decisiveness",
        stakeholderTrust: "Stakeholder Trust",
        resourcefulness: "Resourcefulness"
    };

    var dimensions = Object.keys(labels);

    var coherenceFloor = 70;
    var clearLeadMinimum = 5;
    var equalityTolerance = 0.000000001;

    // Prevent an old global watcher from bypassing loading errors.
    if (
        window.MIGS &&
        typeof window.MIGS.stopNextWatcher === "function"
    ) {
        window.MIGS.stopNextWatcher();
    }

    question.hideNextButton();
    saveField("ArchetypeCalculated", 0);

    try {
        // 1. Read the configuration cached by the loader.
        var scoreJSON = sessionStorage.getItem(
            "migsScoreConfig"
        );

        var archetypeJSON = sessionStorage.getItem(
            "migsArchetypeConfig"
        );

        if (!scoreJSON || !archetypeJSON) {
            throw new Error(
                "Configuration is missing. Pass through the " +
                "configuration refresh before this page."
            );
        }

        var configuration = JSON.parse(scoreJSON);
        var archetypes = JSON.parse(archetypeJSON);

        if (!Array.isArray(archetypes)) {
            throw new Error(
                "The archetype configuration is invalid."
            );
        }

        var archetypeByID = {};

        archetypes.forEach(function (record) {
            if (!record || record.active === false) {
                return;
            }

            var id = String(record.archetypeID || "").trim();

            if (!id || archetypeByID[id]) {
                throw new Error(
                    "Blank or duplicate ArchetypeID: " + id
                );
            }

            archetypeByID[id] = record;
        });

        [
            "archetype_a",
            "archetype_b",
            "archetype_c",
            "archetype_d",
            "archetype_e"
        ].forEach(function (id) {
            if (!archetypeByID[id]) {
                throw new Error(
                    "The content configuration is missing " + id + "."
                );
            }
        });

        // 2. Calculate available points for completed nodes only.
        var maximums = calculateMaximums(configuration, ledger);

        var scores = {};
        var percentages = {};

        dimensions.forEach(function (key) {
            scores[key] = readNumber(
                rawScores[key],
                "Cumulative " + labels[key]
            );

            if (scores[key] < 0) {
                throw new Error(
                    labels[key] + " cannot have a negative total."
                );
            }

            if (
                !isFinite(maximums[key]) ||
                maximums[key] <= 0
            ) {
                throw new Error(
                    labels[key] + " has no available points."
                );
            }

            if (
                scores[key] >
                maximums[key] + equalityTolerance
            ) {
                throw new Error(
                    labels[key] +
                    " exceeds its available maximum. Check scoring " +
                    "totals and configuration versions."
                );
            }

            // Preserve precision; round only for display.
            percentages[key] =
                scores[key] / maximums[key] * 100;
        });

        // 3. Calculate all four valid archetype composites.
        var pairs = [
            ["archetype_a", "enterpriseImpact", "strategicDecisiveness"],
            ["archetype_b", "criticalRigor", "stakeholderTrust"],
            ["archetype_c", "criticalRigor", "resourcefulness"],
            ["archetype_d", "enterpriseImpact", "criticalRigor"]
        ];

        var ranked = pairs.map(function (pair) {
            var composite =
                percentages[pair[1]] + percentages[pair[2]];

            return {
                id: pair[0],
                composite: composite,
                strength: composite / 2
            };
        });

        ranked.sort(function (a, b) {
            return b.composite - a.composite;
        });

        // 4. Apply the coherence floor and lead rules.
        var unaligned =
            ranked[0].strength < coherenceFloor;

        var leadMargin =
            ranked[0].strength - ranked[1].strength;

        var jointIDs = ranked
            .filter(function (record) {
                return Math.abs(
                    record.strength - ranked[0].strength
                ) <= equalityTolerance;
            })
            .map(function (record) {
                return record.id;
            });

        var resultType;
        var primaryID = "";
        var secondaryID = "";

        if (unaligned) {
            resultType = "unaligned";
            primaryID = "archetype_e";
            jointIDs = [];

        } else if (jointIDs.length > 1) {
            resultType = "joint";
            leadMargin = 0;

        } else {
            primaryID = ranked[0].id;
            jointIDs = [];

            if (leadMargin >= clearLeadMinimum) {
                resultType = "clear";
            } else {
                resultType = "blended";
                secondaryID = ranked[1].id;
            }
        }

        var results = {
            method: "pair-composite-70-v1",
            type: resultType,
            primaryID: primaryID,
            secondaryID: secondaryID,
            jointIDs: jointIDs,
            leadMargin: leadMargin,
            coherenceFloor: coherenceFloor,
            clearLeadMinimum: clearLeadMinimum,
            scores: scores,
            maximums: maximums,
            percentages: percentages,
            rankedStrengths: ranked,
            unalignedRuleMet: unaligned,
            scoresVersion:
                sessionStorage.getItem("migsScoreConfigVersion") || "",
            contentVersion:
                sessionStorage.getItem("migsContentVersion") || ""
        };

        // 5. Save the result for reporting and the outcome display.
        saveField("FinalArchetype", primaryID);
        saveField("FinalSecondaryArchetype", secondaryID);
        saveField("FinalArchetypeType", resultType);
        saveField(
            "FinalJointArchetypes",
            JSON.stringify(jointIDs)
        );
        saveField("FinalArchetypeLeadMargin", leadMargin);
        saveField(
            "FinalArchetypeResults",
            JSON.stringify(results)
        );

        sessionStorage.setItem(
            "migsFinalArchetypeResults",
            JSON.stringify(results)
        );

        saveField("ArchetypeCalculated", 1);

        // 6. Show diagnostics only in development mode.
        if (status) {
            if (developmentMode) {
                showDiagnostics(results, archetypeByID);
            } else {
                status.textContent =
                    "Your strategic approach is ready. " +
                    "Select Next to view your results.";
            }
        }

        console.log("Final archetype calculation:", results);
        question.showNextButton();

    } catch (error) {
        // Clear old results so a failed calculation cannot reuse them.
        saveField("ArchetypeCalculated", 0);
        saveField("FinalArchetype", "");
        saveField("FinalSecondaryArchetype", "");
        saveField("FinalArchetypeType", "");
        saveField("FinalJointArchetypes", "[]");
        saveField("FinalArchetypeLeadMargin", "");
        saveField("FinalArchetypeResults", "");

        try {
            sessionStorage.removeItem(
                "migsFinalArchetypeResults"
            );
        } catch (storageError) {
            console.warn(storageError);
        }

        if (status) {
            status.setAttribute("role", "alert");
            status.textContent =
                "The strategic approach could not be calculated. " +
                "Please refresh the page or contact the administrator.";

            if (developmentMode) {
                status.textContent += " " + error.message;
            }
        }

        console.error("Archetype calculation error:", error);
    }


    function calculateMaximums(configuration, scoredLedger) {
        if (
            !configuration ||
            typeof configuration !== "object" ||
            Array.isArray(configuration)
        ) {
            throw new Error(
                "The scoring configuration is invalid."
            );
        }

        var completed = {};
        var counted = {};
        var maximums = {};

        dimensions.forEach(function (key) {
            maximums[key] = 0;
        });

        scoredLedger.split("|").forEach(function (nodeKey) {
            nodeKey = nodeKey.trim();

            if (nodeKey) {
                completed[nodeKey] = true;
            }
        });

        if (!Object.keys(completed).length) {
            throw new Error(
                "No completed nodes were found in ScoredNodes."
            );
        }

        Object.keys(configuration).forEach(function (qid) {
            var choices = configuration[qid];

            if (!choices || !choices["1"]) {
                throw new Error(
                    qid + " is missing ChoicePosition 1."
                );
            }

            var nodeKey = String(
                choices["1"].nodeKey || ""
            ).trim();

            if (!nodeKey) {
                throw new Error(qid + " is missing NodeKey.");
            }

            if (!completed[nodeKey]) {
                return;
            }

            if (counted[nodeKey]) {
                throw new Error(
                    nodeKey + " maps to multiple scored QIDs."
                );
            }

            counted[nodeKey] = qid;

            var nodeMaximums = {};

            dimensions.forEach(function (key) {
                nodeMaximums[key] = -Infinity;
            });

            for (var position = 1; position <= 5; position++) {
                var choice = choices[String(position)];

                if (!choice) {
                    throw new Error(
                        qid + " is missing ChoicePosition " +
                        position + "."
                    );
                }

                if (
                    String(choice.nodeKey || "").trim() !== nodeKey
                ) {
                    throw new Error(
                        qid + " contains inconsistent NodeKeys."
                    );
                }

                dimensions.forEach(function (key) {
                    var value = readNumber(
                        choice[key],
                        qid + ", choice " + position + ", " + key
                    );

                    if (value < 1 || value > 5) {
                        throw new Error(
                            qid + ", choice " + position +
                            ": " + labels[key] +
                            " must be within 1–5."
                        );
                    }

                    nodeMaximums[key] = Math.max(
                        nodeMaximums[key],
                        value
                    );
                });
            }

            dimensions.forEach(function (key) {
                maximums[key] += nodeMaximums[key];
            });
        });

        var missing = Object.keys(completed).filter(
            function (nodeKey) {
                return !counted[nodeKey];
            }
        );

        if (missing.length) {
            throw new Error(
                "Completed nodes are missing from scores.json: " +
                missing.join(", ")
            );
        }

        return maximums;
    }


    function readNumber(rawValue, label) {
        if (
            rawValue === null ||
            rawValue === undefined ||
            String(rawValue).trim() === ""
        ) {
            throw new Error(label + " is blank.");
        }

        var value = Number(rawValue);

        if (!isFinite(value)) {
            throw new Error(label + " is not numeric.");
        }

        return value;
    }


    function saveField(name, value) {
        Qualtrics.SurveyEngine.setJSEmbeddedData(name, value);
    }


    function showDiagnostics(results, archetypeByID) {
        var lines = [
            "Development mode: outcome calculated.",
            "Result type: " + results.type
        ];

        if (results.primaryID) {
            lines.push(
                "Primary: " +
                archetypeByID[results.primaryID].title
            );
        }

        if (results.secondaryID) {
            lines.push(
                "Secondary: " +
                archetypeByID[results.secondaryID].title
            );
        }

        if (results.jointIDs.length) {
            lines.push(
                "Joint leaders: " +
                results.jointIDs.map(function (id) {
                    return archetypeByID[id].title;
                }).join("; ")
            );
        }

        lines.push(
            "Lead margin: " +
            results.leadMargin.toFixed(2) +
            " percentage points",
            "",
            "Normalized dimensions:"
        );

        dimensions.forEach(function (key) {
            lines.push(
                labels[key] + ": " +
                results.scores[key] + " / " +
                results.maximums[key] + " = " +
                results.percentages[key].toFixed(2) + "%"
            );
        });

        lines.push("", "Ranked archetype composites:");

        results.rankedStrengths.forEach(function (record) {
            lines.push(
                archetypeByID[record.id].title +
                ": composite " +
                record.composite.toFixed(2) +
                " / 200; strength " +
                record.strength.toFixed(2) + "%"
            );
        });

        lines.push(
            "",
            "Coherence floor: " + results.coherenceFloor + "%",
            "Below coherence floor: " +
                (results.unalignedRuleMet ? "Yes" : "No")
        );

        status.style.whiteSpace = "pre-wrap";
        status.textContent = lines.join("\n");
    }
});
```
