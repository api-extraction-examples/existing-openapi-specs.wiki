Some of these apps have swagger v2. We want to use V3. We can run these commands to convert them.


```bash
export V2_SPEC_FILE=myapp-v2.yaml
export V3_SPEC_FILE=myapp-v3.yaml

# Optional: Only use this step if you need to download it from a remote URL
export SWAGGER_URL=https://www.refugerestrooms.org/api/swagger_doc.json
curl -o $V2_SPEC_NAME $SWAGGER_URL

# Use the Swagger converter API
curl -X POST "https://converter.swagger.io/api/convert" \
     -H "Content-Type: application/yaml" \
     --data-binary @$V2_SPEC_FILE \
     -o tmp.json

# use yq to convert it to yaml
yq -Poy . tmp.json > $V3_SPEC_FILE

# remove the JSON one
rm $V2_SPEC_FILE
```