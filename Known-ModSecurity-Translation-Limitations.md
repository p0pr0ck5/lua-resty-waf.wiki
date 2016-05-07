This page documents known limitations with the included ModSecurity rule translation tooling.

## Configuration Directives

Most ModSecurity configuration directives are not compatible, as they are designed to configure ModSecurity behavior. The only applicable configuration directives available for translation at this time are:

* `SecRule`
* `SecAction`
* `SecMarker`

`SecDefaultAction` is also parsed out, but is currently ignored by translation tooling.

## Variables

The following variables are **not** supported by translation at this time:

* ARGS_COMBINED_SIZE
* AUTH_TYPE
* DURATION
* ENV
* FILES
* FILES_COMBINED_SIZE
* FILES_NAMES
* FULL_REQUEST
* FULL_REQUEST_LENGTH
* FILES_SIZES
* FILES_TMPNAMES
* FILES_TMP_CONTENT
* GEO
* HIGHEST_SEVERITY
* INBOUND_DATA_ERROR
* MODSEC_BUILD
* MULTIPART_CRLF_LF_LINES
* MULTIPART_FILENAME
* MULTIPART_NAME
* MULTIPART_STRICT_ERROR
* MULTIPART_UNMATCHED_BOUNDARY
* OUTBOUND_DATA_ERROR
* PATH_INFO
* PERF_COMBINED
* PERF_GC
* PERF_LOGGING
* PERF_PHASE1
* PERF_PHASE2
* PERF_PHASE3
* PERF_PHASE4
* PERF_PHASE5
* PERF_RULES
* PERF_SREAD
* PERF_SWRITE
* REMOTE_PORT
* REMOTE_USER
* REQBODY_ERROR
* REQBODY_ERROR_MSG
* REQBODY_PROCESSOR
* REQUEST_BODY_LENGTH
* REQUEST_URI_RAW
* SCRIPT_BASENAME
* SCRIPT_FILENAME
* SCRIPT_GID
* SCRIPT_GROUPNAME
* SCRIPT_MODE
* SCRIPT_UID
* SCRIPT_USERNAME
* SDBM_DELETE_ERROR
* SERVER_ADDR
* SERVER_PORT
* SESSION
* SESSIONID
* STREAM_INPUT_BODY
* STREAM_OUTPUT_BODY
* TIME
* TIME_DAY
* TIME_EPOCH
* TIME_HOUR
* TIME_MIN
* TIME_MON
* TIME_SEC
* TIME_WDAY
* TIME_YEAR
* UNIQUE_ID
* URLENCODED_ERROR
* USERID
* USERAGENT_IP
* WEBAPPID
* WEBSERVER_ERROR_LOG
* XML

## Transformation Functions

The following transforms are **not** supported by translation at this time (note that an unsupported transformation will not prevent translating of the rule; however, be advised this may lead to unexpected behavior depending on the missing translation)::

* cmdLine
* cssDecode
* escapeSeqDecode
* jsDecode
* none
* normalisePathWin
* parityEven7bit
* parityOdd7bit
* parityZero7bit
* removeNulls
* replaceNulls
* urlEncode
* utf8toUnicode

## Actions

The following actions are **not** supported by translation at this time (note that an unsupported action will not prevent translating of the rule; however, be advised this may lead to unexpected behavior depending on the missing translation):

* accuracy
* append
* auditlog
* capture
* ctl
* deprecatevar
* drop
* exec
* log
* maturity
* multiMatch
* pause
* prepend
* proxy
* redirect
* rev
* sanitiseArg
* sanitiseMatched
* sanitiseMatchedBytes
* sanitiseRequestHeader
* sanitiseResponseHeader
* severity
* setuid
* setrsc
* setsid
* setenv
* status
* tag
* ver
* xmlns

## Operators

The following operators are **not** supported by translation at this time:

* detectSQLi
* detectXSS
* fuzzyHash
* geoLookup
* gsbLookup
* inspectFile
* rsub
* strmatch
* validateByteRange
* validateDTD
* validateHash
* validateSchema
* validateUrlEncoding
* validateUtf8Encoding
* verifyCC
* verifyCPF
* verifySSN
