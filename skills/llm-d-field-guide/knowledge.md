# LLM-D Field Guide

# Purpose {#purpose}

This document is intended to be a living document to help capture learnings from hands-on/real world implementations of LLM-D.  Please feel free to add comments/questions, or update content as the tooling evolves or new lessons are learned.

# Contact {#contact}

This document was created by the NA AI Services Team.  For questions or comments please contact Trevor Royer.

[**Purpose	1**](#purpose)

[**Contact	1**](#contact)

[**Dependencies	3**](#dependencies)

[ServiceMesh 3	3](#servicemesh-3)

[LeaderWorkerSet	3](#leaderworkerset)

[Connectivity Link	3](#connectivity-link)

[Cert Manager	3](#cert-manager)

[**Gateway	4**](#gateway)

[**Prerequisites	4**](#prerequisites)

[Configuration	4](#configuration)

[Install Order	6](#install-order)

[**KServe	6**](#kserve)

[Setup	6](#setup)

[Non-LLM-D KServe Configs	6](#non-llm-d-kserve-configs)

[LLMInferenceService	7](#llminferenceservice)

[Object Overview	7](#object-overview)

[Interacting with API	8](#interacting-with-api)

[Magic Annotations/Labels	11](#magic-annotations/labels)

[Secured Endpoints	12](#secured-endpoints)

[Disable Exposing Model Outside the Cluster	12](#disable-exposing-model-outside-the-cluster)

[Spec Details	13](#spec-details)

[Infiniband Configuration	24](#infiniband-configuration)

[**Well Lit Paths	25**](#well-lit-paths)

# 

# Dependencies {#dependencies}

## ServiceMesh 3 {#servicemesh-3}

In 2.25 SM3 will be installed when a user attempts to create an LLMInferenceService object.

SM3 will be installed and pinned to a specific version of SM3 with Manual upgrade approval.  SM3 is installed in the \`openshift-operators\` namespace so all operators in that namespace will be required to be manually approved moving forward.

The manual approval process will prevent all operators in the \`openshift-operators\` namespace from upgrading automatically, and upgrading one operator may force the upgrade of other operators, including Service Mesh 3\.

You can install Service Mesh 3 prior to installing RHOAI, and you should be able to utilize newer versions of Service Mesh 3, but it is unclear what amount of testing Engineering plans to do with different Service Mesh versions.

## LeaderWorkerSet {#leaderworkerset}

The LeaderWorkerSet Operator is listed in the documentation as a requirement, but it is only required for serving large Mixture of Experts (MoE) models split across multiple nodes using vLLM’s expert parallelism.

## Connectivity Link {#connectivity-link}

RHOAI 3.0 requires Connectivity Link for KServe.  Connectivity Link is not required for RHOAI 2.25.

Users must install Connectivity Link and setup the Kuadrant objects per the docs [here](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.0/html/deploying_models/deploying_models#deploying-models-using-distributed-inference_rhoai-user). Connectivity Link does depend on Service Mesh 3 and should be installed after Service Mesh has been installed.

RHOAI also depends on Connectivity Link and will report errors if you attempt to configure the DSC before installing Connectivity Link.

Connectivity Link will install several other dependent operators for you.

## Cert Manager {#cert-manager}

KServe also requires the Cert Manager operator to be installed and available.

## Gateway {#gateway}

LLM-D in 2.25 requires the configuration of the Gateway API and 3.x relies on the Gateway for more capabilities including the Dashboard.

OpenShift AI 3.2 has planned to add back the route capability for Baremetal users.

[https://issues.redhat.com/browse/RHOAIENG-41558](https://issues.redhat.com/browse/RHOAIENG-41558) 

### Prerequisites {#prerequisites}

Gateway API recommends the ability to configure a \`Service\` object with \`type: Loadbalancer\`.  It is possible to configure the Gateway API with a \`Service\` object with \`type: ClusterIP\` but it is not recommended and would require a Support Exception.

You can read more about \`Service\` types [here](https://www.densify.com/kubernetes-autoscaling/kubernetes-service-load-balancer/).

Most cloud environments will have the capability to provision  \`type: Loadbalancer\`, but on-prem environments will likely require tooling such as [MetalLB](https://docs.redhat.com/en/documentation/openshift_container_platform/4.19/html/networking_operators/metallb-operator).

[https://docs.google.com/document/d/13Fbc9vcsQ9FY4vVbn1i9j62-XNZmfAojLM0TQEj\_j\_Q/edit?usp=sharing](https://docs.google.com/document/d/13Fbc9vcsQ9FY4vVbn1i9j62-XNZmfAojLM0TQEj_j_Q/edit?usp=sharing) 

### Configuration {#configuration}

In order to configure the Gateway, you must create a GatewayClass and Gateway object called openshift-ai-inference.

The following is an initial example that can be utilized:

```
---
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: openshift-default
spec:
  controllerName: openshift.io/gateway-controller/v1
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: openshift-ai-inference
  namespace: openshift-ingress
spec:
  gatewayClassName: openshift-default
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: All
```

#### HTTPRoute Hijacking

The above Gateway object allows an HTTPRoute in any namespace to utilize the Gateway.

While this does allow for a large amount of flexibility, it also opens up the possibility of an HTTPRoute in one namespace, hijacking requests that are intended for another service/namespace.

When an HTTPRoute is created it generally includes a \`prefix\` such as \`\<namespace\>/\<service\>\`.  When a Gateway receives a request, it uses that prefix to route the request to the correct service.  While LLM-D does automatically create an HTTPRoute using the \`\<namespace\>/\<service\>\` convention, it does not prevent a user from manually creating their own HTTPRoute in any other namespace with the same prefix.  The HTTPRoute that was generally created first usually gets precedent for requests.

So a user can preemptively create an HTTPRoute matching the expected naming convention in an attempt to hijack requests.

Alternatively, more specific prefixes will also take precedence, even if they were created after the original HTTPRoute.  So an HTTPRoute with a prefix of \`\<namespace\>/\<service\>/v1\` will take precedent over an HTTPRoute with just \`\<namespace\>/\<service\>\`.

##### Mitigation

###### *Limiting AllowedRoutes*

One option for limiting the ability of a bad actor to hijack requests is to limit what namespaces are allowed to interact with the specific Gateway by updating the \`allowedRoutes\` option.

This is a good option if you plan to have a limited number of namespaces that have the ability to create LLMInferenceService instances and all of the users with access to that namespace are trusted actors.

###### *Gateway for Every Namespace*

Another alternative option if you do need to grant multiple users the ability to provision an LLMInferenceService in different namespaces and those owners are not necessarily trusted (e.g. Cluster is a shared environment where users are different customers with access to their own namespace) is to create a separate Gateway instance in each namespace. 

See [LLMinferenceService Gateway Config](#router-gateway---spec.router.gateway) for more details.

## Install Order {#install-order}

At this point in time, the recommended install order is as follows:

* Cert Manager  
* MetalLB (if required)  
* Service Mesh 3  
* Connectivity Link  
* RHOAI

LeaderWorkerSet can be installed at any point, including after the install of RHOAI, but before attempting to deploy an LLM-D instance that utilizes LeaderWorkerSet.

# KServe {#kserve}

## Setup {#setup}

KServe in 2.25 requires the cluster to be setup in RawDeploymentOnly mode as defined here:

[https://docs.redhat.com/en/documentation/red\_hat\_openshift\_ai\_self-managed/2.25/html-single/installing\_and\_uninstalling\_openshift\_ai\_self-managed\_in\_a\_disconnected\_environment/index](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/2.25/html-single/installing_and_uninstalling_openshift_ai_self-managed_in_a_disconnected_environment/index)

3.x removes support for Serverless (aka Advanced) deployments so those additional configures are not required.

### Non-LLM-D KServe Configs {#non-llm-d-kserve-configs}

While this option is not used directly for LLM-D it is recommended.  The DSC will default to \`rawDeploymentServiceConfig: Headless\` but you should update this to \`Headed\`. In 3.x, this option is not presented in the default DSC, and you must manually specify it.

The \`Headless\` option is intended to only be used with WatsonX and \`Headless\` configurations will not properly load balance.

## LLMInferenceService {#llminferenceservice}

### Object Overview {#object-overview}

KServe uses the LLMInferenceService object to create LLM-D instances.

The following is an example of a simple LLMInferenceService that can be utilized for the IntelligentRouting well-lit path:

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  name: gpt-oss-20b
  namespace: demo-llm
spec:
  replicas: 2
  model:
    uri: oci://quay.io/redhat-ai-services/modelcar-catalog:gpt-oss-20b
    name: openai/gpt-oss-20b
  router:
    gateway: {}
    route: {}
    scheduler: {}
  template:
    containers:
      - name: main
        env:
          # disable uvicorn access log to reduce log noise
          - name: VLLM_ADDITIONAL_ARGS
            value: "--disable-uvicorn-access-log"
        resources:
          limits:
            cpu: '4'
            memory: 16Gi
            nvidia.com/gpu: '1'
          requests:
            cpu: '1'
            memory: 8Gi
            nvidia.com/gpu: '1'
    tolerations:
      - effect: NoSchedule
        key: nvidia.com/gpu
        operator: Exists
```

KServe also ships with several LLMInferenceServiceConfig objects that exist in the \`redhat-ods-applications\` namespace.  These Config objects act as templates for a user defined LLMInferenceService.

The LLMInferenceService allows a user to define the components of the object they wish to include, and then override the defaults from the LLMInferenceServiceConfig.

In the example above, we have defined the following components:

```
spec:
  router:
    gateway: {}
    route: {}
    scheduler: {}
```

This will cause the default gateway, route, and scheduler components from the LLMInferenceServiceConfigs to be utilized.

By including the \`spec.template\` section we have added a default vLLM pod and the content that has been added to the \`template\` object will override the defaults from the LLMInferenceServiceConfig.

For example, if I wish to override the default vLLM image, I could specify that in the template section:

```
spec:
  template:
    containers:
      - name: main
        image: my-vllm-image:v1.2.3
```

If you do not specify an image it will instead utilize the default image listed in the LLMInferenceServiceConfig.

### Interacting with API {#interacting-with-api}

To get the API endpoint for a model server, you can get the URL for the specific model server by running the following:

```
oc get llminferenceservice -n <namespace>
NAME          URL                                                                                                    READY   REASON   AGE
gpt-oss-20b   http://ac578b92631974adcb57360897c934f4-177821598.us-east-2.elb.amazonaws.com/llm-d-test/gpt-oss-20b   True             31m
```

In 2.25 you may need to include \`-o wide\` to get the URL.

Alternatively, you can use the Service URL for the Gateway.  The default for the \`openshift-ai-infernce\` Gateway is:

[http://openshift-ai-inference-openshift-default.openshift-ingress.svc.cluster.local](http://openshift-ai-inference-openshift-default.openshift-ingress.svc.cluster.local)

Be sure to include \`/\<namespace\>/\<LLMInferenceService\>\` to correctly route requests to your LLM-D instance.

#### Basic Request Without Auth

When auth is disabled, or when testing with 2.25, you can make a basic request to an endpoint to get the list of available models:

```
curl http://<url>/<namespace>/<llminferenceservice>/v1/models
```

The model returned from v1/models should correspond to the model name set in \`spec.models.name\`. This value will be required in the following examples.

The following is a basic example using the /v1/completions api:

```
  curl -X POST http://<url>/<namespace>/<llminferenceservice>/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
      "model": "<model>",
      "prompt": "Hello, how are you?",
      "max_tokens": 50
    }'
```

The following is a basic example using the /v1/chat/completions api:

```
curl -X POST http://<url>/<namespace>/<llminferenceservice>/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
    "model": "<model>",
    "messages": [
      {
        "role": "system",
        "content": "You are a helpful assistant."
      },
      {
        "role": "user",
        "content": "Write a haiku about APIs."
      }
    ]
}'
```

#### Basic Request With Auth

With Auth enabled on the inference service you will need to provide a Bearer Token for authentication.  You can get your users token by running:

```
oc whoami --show-token
```

Any user account, including ServiceAccounts, with \`get\` permissions on the \`LLMinferenceServices\` will have permission to access the endpoint.

```
curl http://<url>/<namespace>/<llminferenceservice>/v1/models \
  -H "Authorization: Bearer <sha256~...>"
```

The model returned from v1/models should correspond to the model name set in \`spec.models.name\`. This value will be required in the following examples.

The following is a basic example using the /v1/completions api:

```
  curl -X POST http://<url>/<namespace>/<llminferenceservice>/v1/chat/completions \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer <sha256~...>" \
    -d '{
      "model": "<model>",
      "prompt": "Hello, how are you?",
      "max_tokens": 50
    }'
```

The following is a basic example using the /v1/chat/completions api:

```
curl -X POST http://<url>/<namespace>/<llminferenceservice>/v1/chat/completions \
    -H "Content-Type: application/json" \    -H "Authorization: Bearer <sha256~...>" \
    -d '{
    "model": "<model>",
    "messages": [
      {
        "role": "system",
        "content": "You are a helpful assistant."
      },
      {
        "role": "user",
        "content": "Write a haiku about APIs."
      }
    ]
}'
```

### Magic Annotations/Labels {#magic-annotations/labels}

KServe and OpenShift AI will sometimes use “magic annotations/lables” which will change the deployed configurations.  These annotations/labels are often undocumented.

### Secured Endpoints {#secured-endpoints}

This option is not available with RHOAI 2.25  
The following annotation is used to control if an endpoint is secured using Connectivity Link:

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  annotations:
    security.opendatahub.io/enable-auth: 'false'
```

If the annotation is not included, the system will be secured by default, but this item can be explicitly set to \`true\` as well.

**Warning:** This feature is broken in 3.0 and should be resolved in 3.2:

[https://issues.redhat.com/browse/RHOAIENG-39326](https://issues.redhat.com/browse/RHOAIENG-39326) 

If you do not have Connectivity Link installed, you must explicitly set the annotation to \`false\`.  If the annotation is omitted it will attempt to utilize Connectivity Link and will have errors.

### Disable Exposing Model Outside the Cluster {#disable-exposing-model-outside-the-cluster}

At this point in time, there is no way to prevent an LLM-D instance served with an LLMInferenceService from being exposed outside of the cluster.

#### Display Labels

The following are labels used for display purposes in the RHOAI Dashboard:

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  annotations:
    opendatahub.io/connections: gpt-oss-20b
    opendatahub.io/hardware-profile-name: nvidia-gpu-serving
    opendatahub.io/hardware-profile-namespace: redhat-ods-applications
    opendatahub.io/model-type: generative
    openshift.io/display-name: gpt-oss-20b
  labels:
    opendatahub.io/dashboard: "true"
```

### Spec Details {#spec-details}

#### Model

The model section is used to define details about the model that will be served by the model server instance.  The most commonly used features are the \`uri\` and \`name\` fields.

\`uri\` works similar to the URI option available in the InferenceService and supports a number of different formats:

* HuggingFace: hf://\<registry\>/\<model-name\>  
* S3: s3://\<url-to-model\>  
* Pvc: pvc://\<pvc-name\>/\<optional-subfolder-in-pvc\>  
* ModelCar: oci://\<registry\>/\<repo\>/\<image\>:\<tag\>

\`name\` will be used as the name of the model that will be advertised in the \`/v1/models\` endpoint.  As a general best practice, it is recommended to match this to the provider and model name as published on HuggingFace (e.g. \`meta-llama/Llama-3.3-70B-Instruct\`).

#### “Main” vLLM Instance

The LLMInferenceService will deploy a “main” vLLM instance.  This instance is configured directly under the \`spec\` object unlike other configurations in the LLMInferenceService object.

The number of vLLM replicas can be configured by setting \`spec.replicas\` and additional configurations can be set under \`spec.template\`.

LLM-D does not support autoscaling vLLM replicas at this point in time but it is planned for RHOAI 3.4.

The \`spec.template\` section corresponds to the commonly used pod template, and will override any values created in the \`kserve-config-llm-template\` LLMInferenceServiceConfig located in the redhat-ods-applications namespace.  It is important to note that when adding a list item to the LLMInferenceService, it is sometimes additive, such as adding an environment variable, but other times it will replace the default list entirely, such as the args.  Take care in ensuring you understand what you are replacing and how that will override or add to the default configurations.

##### Common Template Configs

###### *Resources*

Resource requests/limits not included in the default template at all and are usually required to be user defined, especially for GPU resources.

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  name: example
spec:
  template:
    containers:
      - name: main
        resources:
          limits:
            cpu: '4'
            memory: 16Gi
            nvidia.com/gpu: '1'
          requests:
            cpu: '1'
            memory: 8Gi
            nvidia.com/gpu: '1'

```

###### *Tolerations*

Tolerations are another commonly required configuration that will be required to configure a vLLM instance to run on the GPU node.  The default LLMInferenceServiceConfig does not include any tolerations.

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  name: example
spec:
  template:
    tolerations:
      - effect: NoSchedule
        key: nvidia.com/gpu
        operator: Exists
```

###### *Probes*

The default LLMInferenceServiceConfig does include Readiness and Liveness probes, but they may not be appropriately configured for serving large models.  The current template uses a large initialDelay on the liveness probe to allow enough time for the model to start, so it will be slow to start, even for small models, and large models will often fail entirely.

Instead, it is recommended to reduce the initialDelay on the livenessProbe and add a startupProbe with a large enough failureThreshold to allow for your model to reasonably start.

This will allow smaller models to start faster, and allow larger models to start successfully as well.

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  name: example
spec:
  template:
    containers:
      - name: main
        livenessProbe:
          initialDelaySeconds: 10
        startupProbe:
          httpGet:
            path: /health
            port: 8000
            scheme: HTTPS
          initialDelaySeconds: 15
          timeoutSeconds: 10
          periodSeconds: 10
          failureThreshold: 60
```

RFE to improve this can be found here:  
[https://issues.redhat.com/browse/RHAIRFE-916](https://issues.redhat.com/browse/RHAIRFE-916) 

###### *VLLM\_ADDITIONAL\_ARGS Env Variable*

The default LLMInferenceServiceConfig is constructed in such a way that it is not easy to add additional arguments to vLLM in a traditional kubernetes way (such as by adding the \`args\` option).  Instead, the template expects that you add additional arguments in an environment variable called \`VLLM\_ADDITIONAL\_ARGS\`.

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  name: example
spec:
  template:
    containers:
      - name: main
        env:
          # disable uvicorn access log to reduce log noise
          - name: VLLM_ADDITIONAL_ARGS
            value: "--disable-uvicorn-access-log"
```

\`--disable-uvicorn-access-log\` is one recommended argument to set for vLLM.  Without it, vLLM will log every time the \`/metrics\` endpoint is accessed by the Scheduler, which occurs about 20 times every second, and will quickly overwhelm the logging capabilities of k8s.

Other commonly used vLLM arguments can be configured here as well for things such as \`--max-model-len\` or any other additional arguments you would need to set.

**Warning**  
When attempting to apply “additional args” through the UI, they will be added to the \`args\` section, which will break the model server.

#### Prefill vLLM \- spec.prefill

The Prefill/Decode Disaggregation pattern relies on the addition of a Prefill vLLM instance.  The “main” vLLM instance will take the role of the “Decode” instance and the Prefill instance will be setup using the \`spec.prefill\` object.

The \`spec.prefill\` section follows the same pattern as the “main” vLLM instance and will contain both \`spec.prefill.replicas\` and \`spec.prefill.template\`.

Many of the same configurations that are set on \`spec.template\` should be duplicated in the \`spec.prefill.template\` section, such as tolerations and resources.

##### Prefill/Decode Specific Arguments/Environment Variables

The following are some additional arguments and environment variables that may need to be set/configured in both the “main” vLLM instance as well as the prefill instance when using the prefill/decode pattern.

\`--kv-transfer-config '{\\"kv\_connector\\":\\"NixlConnector\\",\\"kv\_role\\":\\"kv\_both\\"}'\`

This option enables the KV Cache transfer between the prefill/decode instances.

\`--block-size 128\`

Increasing the block size is recommended for improving the KV Cache transfer.

The VLLM\_NIXL\_SIDE\_CHANNEL\_HOST environment variable should also be configured to the podIP to be enabled as part of the KV Cache transfer.

```
env:
  - name: VLLM_NIXL_SIDE_CHANNEL_HOST
    valueFrom:
      fieldRef:
        fieldPath: status.podIP
```

#### Router Gateway \- spec.router.gateway {#router-gateway---spec.router.gateway}

The Gateway object is recommended to be included in every deployment, but will not generally need any additional configuration. 

The Gateway component can be used to configure an LLM-D instance to use a gateway other than \`openshift-ai-inference\` in the \`openshift-ingress\` namespace:

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  name: example
spec:
  router:
    gateway:      ref:
        - name: my-gateway
          namespace: my-namespace
```

Unlike other LLMInferenceService objects, the Gateway does not default to a value present in a LLMInferenceServiceConfig, instead this is a configuration in the KServe controller.

Creating a Gateway instance per namespace and setting the gateway ref can be one useful method for mitigating Gateway Hijacking attacks.

#### Router Route \- spec.router.route

The Route component is used to create an HTTPRoute object.

The Route should be included in all LLMInferenceService objects but will not need customization in the majority of situations.

#### Router Scheduler \- spec.router.scheduler

The Scheduler component is used to create the LLM-D Scheduler pod.  The Scheduler uses the Gateway API Inference Extension to help process requests and tell the Gateway API which vLLM instance to route requests to.  The Scheduler pod is also responsible for polling the vLLM instances in the replica pool to collect metrics/information about each vLLM instance including things like load and current KV Cache data to help make a decision on which vLLM pod to route the request to.

##### High Availability

The scheduler currently deploys with a single replica and does not support the ability to deploy multiple replicas.

However, in the event that the Scheduler pod fails, requests 

##### EndpointPicker

The EndpointPicker config is one of the most important configurations for LLM-D.

While the EndpointPicker config does utilize YAML, it is important to note that it is not a Kubernetes object.

You can read more about the EndpointPicker here:  
[https://gateway-api-inference-extension.sigs.k8s.io/guides/epp-configuration/config-text/](https://gateway-api-inference-extension.sigs.k8s.io/guides/epp-configuration/config-text/)

A default EndpointPicker is automatically configured if one is not provided.  In RHOAI 2.25/3.0, the default is not obvious but in future releases the EndpointPicker should be more easily viewed in the Scheduler pod YAML if a user has not provided one.

###### *2.25/3.0 Default*

```
apiVersion: inference.networking.x-k8s.io/v1alpha1
kind: EndpointPickerConfig
plugins:
- type: single-profile-handler
- type: prefix-cache-scorer
- type: load-aware-scorer
- type: max-score-picker
schedulingProfiles:
- name: default
  plugins:
  - pluginRef: prefix-cache-scorer
    weight: 2.0
  - pluginRef: load-aware-scorer
    weight: 1.0
  - pluginRef: max-score-picker
```

In RHOAI 2.25/3.0, the EndpointPickerConfig is static for all configurations, and is not appropriate for Prefill/Decode Disaggregation.  Users will need to manually configure an EndpointPickerConfig for use with Prefill/Decode.

In a future release of RHOAI 3.x that will include KServe v0.16, KServe will more dynamically configure the default EndpointPickerConfig based on the presence of the \`spec.prefill\` section.  You can see the default configurations for both scenarios here:

[https://github.com/opendatahub-io/kserve/blob/e41365aaeb5f1fff96c6dda5995ae86445bd8911/pkg/controller/v1alpha1/llmisvc/scheduler.go\#L349](https://github.com/opendatahub-io/kserve/blob/e41365aaeb5f1fff96c6dda5995ae86445bd8911/pkg/controller/v1alpha1/llmisvc/scheduler.go#L349)

###### *Configuration*

Plugins are one of the main driving features of the EndpointPicker.  These options help to determine the behavior of which endpoint will receive the request.

The Inference Scheduler is based on the Gateway API Inference Extension and includes all of the plugins available directly from the [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/guides/epp-configuration/config-text/#plugin-configuration) as well as several plugins created specifically for the [LLM-D Inference Scheduler](https://github.com/llm-d/llm-d-inference-scheduler/blob/main/docs/architecture.md#plugin-configuration).

###### **Plugins vs SchedulingProfile**

The two main features of the EndpointPicker are Plugins and schedulingProfiles. Plugins are how new capabilities are available to the EndpointPicker and the SchedulingProfile helps to determine how those capabilities are utilized.

**Plugin Types**

EndpointPicker Plugins have several different types of capabilities.  A single plugin can support multiple capabilities.

The EndpointPicker Scheduling follows three general phases that correspond to these capabilities

Filter \-\> Score \-\> Pick

Plugins should generally be applied to the schedulingProfile in this order.

**Handlers**

Handlers help to determine which schedulerProfile to utilize. If a single profile is being utilized you will generally utilize the \`single-profile-handler\`, but when using prefill/decode disaggregation, you will likely utilize the \`pd-profile-handler\` and provide a dedicated \`prefill\` and \`decode\` schedulingProfiles.

**Filters**

Filters are responsible for filtering out endpoints that do not suit the intended requirement.  For example, the \`prefill-filter\` plugin will exclude all instances that are not \`prefill\` instances of vLLM.

**Scorers**  
Scorers are responsible for evaluating and ranking instances based on a specific parameter.  For example, the \`prefix-cache-scorer\` is responsible for evaluating the prefix cache in each vLLM instance and ranking them based on the likelihood of that request getting a prefix cache hit.

Only instances that meet the filter requirements are evaluated.

**Pickers**

Pickers are responsible for the ultimate decision of choosing which vLLM instance a request is submitted to.  The most common picker, max-score-picker, uses weighted scores of all the scorers to pick an instance.

**Available Plugins**

**Handlers**

**single-profile-handler**

Selects a single schedulingProfile and applies it to all inference requests globally. This plugin should be used when not utilizing prefill/decode disaggregation and expects a single schedulingProfile named \`default\`.

**pd-profile-handler**

Selects a scheduling profile for prefill and decode activities.  The \`pd-profile-handler\` expects multiple schedulingProfiles to be configured named \`prefill\` and \`decode\`.  Additionally, this handler allows you to configure a \`threshold\` parameter which will allow requests with character limits below the threshold to have both prefill and decode processes to be handled by a single decode instance.

**prefill-header-handler**

Used in conjunction with the pd-profile-handler to set the prefill profile.  The plugin expects that a scheduleProfile named \`prefill\` exists, or you can configure an additional parameter if you wish to call it something else.

**Filters**

**prefill-filter**

Filters out endpoints that cannot satisfy prefill-related constraints, such as cache availability or capacity. It ensures only suitable backends are considered for scoring and picking. Use it to enforce hard constraints before scoring occurs.

**decode-filter**

Filters out endpoints that cannot satisfy decode-related constraints, such as cache availability or capacity. It ensures only suitable backends are considered for scoring and picking. Use it to enforce hard constraints before scoring occurs.

**by-label-selector**

Filters pods using standard k8s labels.

**Scorers**

**prefix-cache-scorer**

Scores endpoints based on how much of the request’s prompt prefix already exists in the model’s cache. This increases cache reuse and reduces token prefill latency. Use it for LLM workloads with repeated or overlapping prompts.

[**precise-prefix-cache-scorer**](https://github.com/llm-d/llm-d-inference-scheduler/blob/main/docs/architecture.md#preciseprefixcachescorer)

Unlike prefix-cache-scorer, which relies on estimations based on scheduling history, the precise-prefix-cache-scorer tracks the real-time KV-cache states across the vLLM instances to provide more accurate scoring. Use it for high-throughput LLM environments where cache eviction is frequent and the cost of a “cache miss” is high (e.g., strict SLOs). See [**example configuration**](https://github.com/red-hat-data-services/kserve/blob/main/docs/samples/llmisvc/precise-prefix-kv-cache-routing/llm-inference-service-qwen2-7b-gpu-kv-cache-routing.yaml)

At this point in time the precise-prefix-cache-scorer does require the Inference Scheduler to pull the tokenizer directly from HuggingFace which may not be possible in many disconnected environments.

**load-aware-scorer**

Scores endpoints according to current load metrics such as active requests or resource pressure. It helps avoid overloading busy backends and improves tail latency. Use it in dynamic environments with uneven traffic patterns.

**kv-cache-utilization-scorer**

Scores endpoints based on available or utilized KV cache capacity. This helps route requests to backends that can handle longer contexts efficiently. Use it for long-context or high-throughput LLM workloads.

**Warning:** The inference scheduler defaults in 3.0 and 3.2 break this feature. To enable this feature, overwrite the default with:

```

apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
spec:
 router:
   scheduler:
     template:
       containers:
         - args:
           - --kv-cache-usage-percentage-metric
             - vllm:kv_cache_usage_perc
```

 There is an open bug tracking this issue here: [https://issues.redhat.com/browse/RHOAIENG-41868](https://issues.redhat.com/browse/RHOAIENG-41868)

**queue-scorer**

Scores endpoints based on queue depth or expected wait time. It reduces request latency by steering traffic away from backed-up backends.

**active-request-scorer**

Scores endpoints based on the number of active requests being served per pod.

**session-affinity-scorer**

Scores endpoints based on the chance that a pod was used for the same session.

**no-hit-lru-scorer**

Scores endpoints based on “least recently used” (LRU) to help distribute requests that do not have a KV Cache hit across pods and allows the KV Cache to be more evenly distributed across endpoints.

**lora-affinity-scorer**

Boosts scores for endpoints that already have the required LoRA adapters loaded. This avoids costly adapter reloads and improves request latency. Use it in fine-tuned or multi-adapter LLM deployments.

**Pickers**

**max-score-picker**  
Selects the endpoint with the highest combined score from all preceding scorers. It enforces deterministic “best candidate wins” behavior. Use it when you want strict optimization rather than probabilistic routing.

**random-picker**

Chooses an endpoint randomly from the eligible set. It provides simple, stateless load distribution without metrics or scoring. Use it for testing, and comparing results to intelligent routing.

**weighted-random-picker**

Randomly selects an endpoint using weights derived from scoring or capacity signals. It balances traffic while still favoring better-performing backends. Use it when you want softer optimization than strict max-score selection.

### Infiniband Configuration {#infiniband-configuration}

Infiniband is generally recommended (required for performance) for the Prefill/Decode Disaggregation pattern since the KV Cache is transferred between pods.  When Inifiband/RoCE is not available, KV Cache Transfer falls back to TCP, even when on the same node, which will result in extremely slow performance.

```
apiVersion: serving.kserve.io/v1alpha1
kind: LLMInferenceService
metadata:
  name: example
  annotations:
    k8s.v1.cni.cncf.io/networks: roce-p2
spec:
  template:
    containers:
      - name: main
        env:
          - name: KSERVE_INFER_ROCE
            value: "true"
	     # optionally set UCX env variable to more debug logs
          - name: UCX_PROTO_INFO
            value: "y"
        resources:
          limits:
            rdma/roce_gdr: 1
          requests:
            rdma/roce_gdr: 1
  prefill:
    template:
      containers:
        - name: main
          env:
            - name: KSERVE_INFER_ROCE
              value: "true"
		# optionally set UCX env variable to more debug logs
            - name: UCX_PROTO_INFO
              value: "y"
          resources:
            limits:
              rdma/roce_gdr: 1
            requests:
              rdma/roce_gdr: 1

```

# Well Lit Paths {#well-lit-paths}

Intelligent Routing

Prefill/Decode Disagregation

Wide Expert Parallelism

