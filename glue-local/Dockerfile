FROM public.ecr.aws/glue/aws-glue-libs:glue_libs_4.0.0_image_01

# Workspace
WORKDIR /app

# Install Python libs
COPY glue_job/requirements.txt .
RUN pip3 install -r requirements.txt --no-cache-dir

# Copy code
COPY glue_job/ ./glue_job/

ENV PYTHONPATH="/app/glue_job:${PYTHONPATH}"