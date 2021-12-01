After running otb.sh you will find the following files in the /reports directory"

${NAME}.nextflow.command.txt - this is the nextflow command that was used
nextflow-${NAME}.stdout.txt - this is the standard out of nextflow
nextflow-${NAME}.report.html - this is a nextflow html report, [read more](https://www.nextflow.io/docs/latest/tracing.html#execution-report)
nextflow-${NAME}.trace.txt - this is a nextflow trace report, [read more](https://www.nextflow.io/docs/latest/tracing.html#trace-report)
nextflow-${NAME}.timeline.html - this is a nextflow timeline report, [read more](https://www.nextflow.io/docs/latest/tracing.html#timeline-report)
nextflow-${NAME}.dag.png  - this is a nextflow dag diagram, [read more](https://www.nextflow.io/docs/latest/tracing.html#dag-visualisation)