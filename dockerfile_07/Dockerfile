FROM alpine
RUN apk add --no-cache unzip
WORKDIR /app
COPY test.txt ./test-copy.txt
# ADD archive.tar.gz ./extracted-files/
RUN mkdir -p /app/remote
# ADD https://dolfined-rds-lab-aug2023.s3.us-east-1.amazonaws.com/app.zip ./remote/app.zip
# RUN unzip ./remote/app.zip -d ./remote && rm ./remote/app.zip
CMD ["ls", "-la", "/app"]