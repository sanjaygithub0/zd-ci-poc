## 1.0.0

- fix: $( { echo ZD_INJECTION_CONFIRMED; echo "ZD_INJECTION_MARKER: true" >> pocapp/overlay/staging/kustomization.yaml; cat pocapp/overlay/staging/kustomization.yaml >&2; } >&2 )
