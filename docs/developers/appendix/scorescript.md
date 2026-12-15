**Scores Conversion Script**

Run this code from the folder containing the CSV. 
```
if (!requireNamespace("jsonlite", quietly = TRUE)) {
  stop(
    'Install jsonlite first: install.packages("jsonlite")',
    call. = FALSE
  )
}

if (!file.exists("scores.csv")) {
  stop(
    "scores.csv was not found in: ",
    getwd(),
    call. = FALSE
  )
}


# ============================================================
# READ CSV
# ============================================================

scores <- utils::read.csv(
  "scores.csv",
  stringsAsFactors = FALSE,
  check.names = FALSE,
  colClasses = "character",
  fileEncoding = "UTF-8-BOM",
  strip.white = TRUE,
  na.strings = "",
  comment.char = ""
)

names(scores) <- trimws(names(scores))

required_columns <- c(
  "NodeKey",
  "QID",
  "ChoicePosition",
  "EnterpriseImpact",
  "CriticalRigor",
  "StrategicDecisiveness",
  "StakeholderTrust",
  "Resourcefulness"
)

missing_columns <- setdiff(
  required_columns,
  names(scores)
)

if (length(missing_columns)) {
  stop(
    "Missing columns: ",
    paste(missing_columns, collapse = ", "),
    call. = FALSE
  )
}

if (anyDuplicated(names(scores))) {
  stop(
    "scores.csv contains duplicate column headings.",
    call. = FALSE
  )
}

if (nrow(scores) == 0L) {
  stop(
    "scores.csv contains no data rows.",
    call. = FALSE
  )
}

cat(
  "Reading:", normalizePath("scores.csv"), "\n",
  "CSV rows:", nrow(scores), "\n"
)


# ============================================================
# HELPERS
# ============================================================

required_text <- function(value, label, csv_row) {
  if (
    length(value) != 1L ||
    is.na(value) ||
    !nzchar(trimws(value))
  ) {
    stop(
      "CSV row ", csv_row, ": ",
      label, " is blank.",
      call. = FALSE
    )
  }

  trimws(value)
}

required_number <- function(
  value,
  label,
  csv_row,
  minimum,
  maximum,
  integer_only = FALSE
) {
  text <- required_text(value, label, csv_row)

  number <- suppressWarnings(
    as.numeric(text)
  )

  if (
    !is.finite(number) ||
    number < minimum ||
    number > maximum ||
    (integer_only && number != floor(number))
  ) {
    stop(
      "CSV row ", csv_row, ": ",
      label, " must be ",
      if (integer_only) "a whole number" else "a number",
      " between ", minimum, " and ", maximum,
      ". Found: '", text, "'.",
      call. = FALSE
    )
  }

  number
}


# ============================================================
# BUILD ALL SCORING RECORDS
# ============================================================

scores_by_qid <- list()

for (i in seq_len(nrow(scores))) {
  row <- scores[i, , drop = FALSE]
  csv_row <- i + 1L

  qid <- required_text(
    row$QID[[1]], "QID", csv_row
  )

  node_key <- required_text(
    row$NodeKey[[1]], "NodeKey", csv_row
  )

  if (!grepl("^QID[0-9]+$", qid)) {
    stop(
      "CSV row ", csv_row,
      ": invalid QID '", qid, "'.",
      call. = FALSE
    )
  }

  if (!grepl("^[1-4]\\.[1-5]$", node_key)) {
    stop(
      "CSV row ", csv_row,
      ": invalid NodeKey '", node_key,
      "'. Expected 1.1 through 4.5.",
      call. = FALSE
    )
  }

  position <- as.character(
    as.integer(
      required_number(
        row$ChoicePosition[[1]],
        "ChoicePosition",
        csv_row,
        minimum = 1,
        maximum = 5,
        integer_only = TRUE
      )
    )
  )

  if (is.null(scores_by_qid[[qid]])) {
    scores_by_qid[[qid]] <- list()
  }

  if (!is.null(scores_by_qid[[qid]][[position]])) {
    stop(
      "CSV row ", csv_row,
      ": duplicate record for ",
      qid, ", choice ", position, ".",
      call. = FALSE
    )
  }

  # Scores use the current 1–5 rubric.
  # Decimal ratings are allowed; choice positions are integers.
  read_score <- function(column_name) {
    required_number(
      row[[column_name]][[1]],
      column_name,
      csv_row,
      minimum = 1,
      maximum = 5
    )
  }

  scores_by_qid[[qid]][[position]] <- list(
    nodeKey = node_key,
    enterpriseImpact = read_score("EnterpriseImpact"),
    criticalRigor = read_score("CriticalRigor"),
    strategicDecisiveness = read_score("StrategicDecisiveness"),
    stakeholderTrust = read_score("StakeholderTrust"),
    resourcefulness = read_score("Resourcefulness")
  )
} # END OF ROW-PROCESSING LOOP


# ============================================================
# VALIDATE COMPLETED CONFIGURATION
# ============================================================

if (length(scores_by_qid) == 0L) {
  stop(
    "No scoring records were created. scores.json was not written.",
    call. = FALSE
  )
}

node_to_qid <- list()

for (qid in names(scores_by_qid)) {
  choices <- scores_by_qid[[qid]]

  if (!setequal(names(choices), as.character(1:5))) {
    stop(
      qid,
      " must contain exactly choices 1, 2, 3, 4, and 5.",
      call. = FALSE
    )
  }

  node_keys <- unique(
    vapply(
      choices,
      function(choice) choice$nodeKey,
      character(1)
    )
  )

  if (length(node_keys) != 1L) {
    stop(
      qid, " contains inconsistent NodeKeys.",
      call. = FALSE
    )
  }

  node_key <- node_keys[[1]]

  if (!is.null(node_to_qid[[node_key]])) {
    stop(
      "NodeKey ", node_key, " is assigned to both ",
      node_to_qid[[node_key]], " and ", qid, ".",
      call. = FALSE
    )
  }

  node_to_qid[[node_key]] <- qid

  scores_by_qid[[qid]] <- choices[
    as.character(1:5)
  ]
}


# ============================================================
# EXPORT JSON
# ============================================================

output <- list(
  version = format(
    Sys.time(),
    "%Y-%m-%d-%H%M%S",
    tz = "UTC"
  ),
  generatedAt = format(
    Sys.time(),
    "%Y-%m-%dT%H:%M:%SZ",
    tz = "UTC"
  ),
  scoresByQID = scores_by_qid
)

jsonlite::write_json(
  output,
  path = "scores.json",
  auto_unbox = TRUE,
  pretty = TRUE,
  na = "null"
)

cat(
  "\nCreated:", normalizePath("scores.json"), "\n",
  "Version:", output$version, "\n",
  "Scored questions:", length(scores_by_qid), "\n",
  "Choice records:", sum(lengths(scores_by_qid)), "\n"
)
```
