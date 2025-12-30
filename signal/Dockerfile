FROM gcr.io/distroless/base:debug

# Run as non-root user for security
USER 1001
ENTRYPOINT [ "/go/bin/netbird-signal","run" ]
CMD ["--log-file", "console"]
COPY netbird-signal /go/bin/netbird-signal
