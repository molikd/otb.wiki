After running otb.sh you will find the following files in the /reports directory, ${NAME} is determined by `./otb.sh` -n or `./otb.sh --name`

***

1. ${NAME}.nextflow.command.txt - this is the nextflow command that was used
1. nextflow-${NAME}.stdout.txt - this is the standard out of nextflow
1. nextflow-${NAME}.report.html - this is a nextflow html report, [read more](https://www.nextflow.io/docs/latest/tracing.html#execution-report)
1. nextflow-${NAME}.trace.txt - this is a nextflow trace report, [read more](https://www.nextflow.io/docs/latest/tracing.html#trace-report)
1. nextflow-${NAME}.timeline.html - this is a nextflow timeline report, [read more](https://www.nextflow.io/docs/latest/tracing.html#timeline-report)
1. nextflow-${NAME}.dag.png  - this is a nextflow dag diagram, [read more](https://www.nextflow.io/docs/latest/tracing.html#dag-visualisation)