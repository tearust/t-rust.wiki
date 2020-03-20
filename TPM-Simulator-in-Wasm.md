In our first step, let's reuse https://google.github.io/tpm-js/ as the simulator. 
Make a real TPM interface is a big job. We probably do not have resources at this moment. In order to demo the whole workflow, we can just use a TPM simulator. I found the Google's TPM-JS is small and easy to use. 

Rebuild the https://google.github.io/tpm-js/wasm/bindings.wasm from the source. 
# Import objects
Because we are not going to use this wasm in a web browser, we need to have import objects to wasm runtime. 

# Exports
All existing API which TPM-JS is using should be included in the exports. Runtime or other wasm modules (most likely the Remote Attestation module) can call these API. 

Please reference https://github.com/google/tpm-js/blob/master/html/js/main.js for all the APIs , for example: SimGetPcr, or  SimGetEndorsementSeed.

# How Remote Attestation call TPM Simulator?
Remote Attestation (RA) is another wasm module. Function inside one wasm module cannot directly call any function in another wasm module at this moment. So we should use import function and export function to "bridge" two modules.

When an HSM needs to collect PCR data to send to other RA verifiers, the workflow is:
- Runtime starts RA module with imports including a function import_get_pcr_from_tpm()
- RA module call get_pcr_from_tpm()
- import_get_pcr_from_tpm() is a function inside runtime (rust). The code in this function calls another function export_get_pcr_from_tpm()
- the function export_get_pct_from_tpm() is one of the exports from TPM simulator wasm module. So this function call actually calls the function inside TPM simulator wasm module. So that it will output the PCR value, all the way back to the caller: RA module.

Therefore, we can bridge the call from one wasm module to another.



# 