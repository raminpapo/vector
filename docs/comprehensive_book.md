# Vector Repository: Comprehensive Documentation Book

## Introduction

This comprehensive book contains the complete documentation for the Vector repository,
organized by directory structure. Each chapter corresponds to a major directory in the
repository.

## Table of Contents

1. [benches/codecs](#benches-codecs)
2. [benches/dnstap](#benches-dnstap)
3. [benches](#benches)
4. [benches/lua_deps](#benches-lua_deps)
5. [benches/transform](#benches-transform)
6. [changelog.d](#changelog-d)
7. [config](#config)
8. [config/examples](#config-examples)
9. [config/examples/namespacing](#config-examples-namespacing)
10. [distribution/debian](#distribution-debian)
11. [distribution/debian/scripts](#distribution-debian-scripts)
12. [distribution](#distribution)
13. [distribution/docker/alpine](#distribution-docker-alpine)
14. [distribution/docker/debian](#distribution-docker-debian)
15. [distribution/docker/distroless-libc](#distribution-docker-distroless-libc)
16. [distribution/docker/distroless-static](#distribution-docker-distroless-static)
17. [distribution/docker](#distribution-docker)
18. [distribution/helm](#distribution-helm)
19. [distribution/init.d](#distribution-init-d)
20. [distribution/kubernetes](#distribution-kubernetes)
21. [distribution/kubernetes/vector-agent](#distribution-kubernetes-vector-agent)
22. [distribution/kubernetes/vector-aggregator](#distribution-kubernetes-vector-aggregator)
23. [distribution/kubernetes/vector-stateless-aggregator](#distribution-kubernetes-vector-stateless-aggregator)
24. [distribution/msi](#distribution-msi)
25. [distribution/rpm](#distribution-rpm)
26. [distribution/systemd](#distribution-systemd)
27. [lib/codecs](#lib-codecs)
28. [lib/codecs/src/common](#lib-codecs-src-common)
29. [lib/codecs/src/decoding](#lib-codecs-src-decoding)
30. [lib/codecs/src/decoding/format](#lib-codecs-src-decoding-format)
31. [lib/codecs/src/decoding/framing](#lib-codecs-src-decoding-framing)
32. [lib/codecs/src](#lib-codecs-src)
33. [lib/codecs/src/encoding/chunking](#lib-codecs-src-encoding-chunking)
34. [lib/codecs/src/encoding](#lib-codecs-src-encoding)
35. [lib/codecs/src/encoding/format](#lib-codecs-src-encoding-format)
36. [lib/codecs/src/encoding/framing](#lib-codecs-src-encoding-framing)
37. [lib/codecs/tests/bin](#lib-codecs-tests-bin)
38. [lib/codecs/tests/data/avro](#lib-codecs-tests-data-avro)
39. [lib/codecs/tests/data/avro/generated](#lib-codecs-tests-data-avro-generated)
40. [lib/codecs/tests/data](#lib-codecs-tests-data)
41. [lib/codecs/tests/data/native_encoding](#lib-codecs-tests-data-native_encoding)
42. [lib/codecs/tests/data/native_encoding/json](#lib-codecs-tests-data-native_encoding-json)
43. [lib/codecs/tests/data/native_encoding/json/pre-v24](#lib-codecs-tests-data-native_encoding-json-pre-v24)
44. [lib/codecs/tests/data/native_encoding/json/pre-v34](#lib-codecs-tests-data-native_encoding-json-pre-v34)
45. [lib/codecs/tests/data/native_encoding/json/pre-v41](#lib-codecs-tests-data-native_encoding-json-pre-v41)
46. [lib/codecs/tests/data/native_encoding/proto](#lib-codecs-tests-data-native_encoding-proto)
47. [lib/codecs/tests/data/native_encoding/proto/pre-v24](#lib-codecs-tests-data-native_encoding-proto-pre-v24)
48. [lib/codecs/tests/data/native_encoding/proto/pre-v34](#lib-codecs-tests-data-native_encoding-proto-pre-v34)
49. [lib/codecs/tests/data/native_encoding/proto/pre-v41](#lib-codecs-tests-data-native_encoding-proto-pre-v41)
50. [lib/codecs/tests/data/protobuf](#lib-codecs-tests-data-protobuf)
51. [lib/codecs/tests/data/protobuf/pbs](#lib-codecs-tests-data-protobuf-pbs)
52. [lib/codecs/tests/data/protobuf/protos](#lib-codecs-tests-data-protobuf-protos)
53. [lib/codecs/tests/data/protobuf/protos/google](#lib-codecs-tests-data-protobuf-protos-google)
54. [lib/codecs/tests/data/protobuf/protos/google/protobuf](#lib-codecs-tests-data-protobuf-protos-google-protobuf)
55. [lib/codecs/tests](#lib-codecs-tests)
56. [lib/dnsmsg-parser/benches](#lib-dnsmsg-parser-benches)
57. [lib/dnsmsg-parser](#lib-dnsmsg-parser)
58. [lib/dnsmsg-parser/src](#lib-dnsmsg-parser-src)
59. [lib/dnstap-parser](#lib-dnstap-parser)
60. [lib/dnstap-parser/proto](#lib-dnstap-parser-proto)
61. [lib/dnstap-parser/src](#lib-dnstap-parser-src)
62. [lib/dnstap-parser/src/vrl_functions](#lib-dnstap-parser-src-vrl_functions)
63. [lib](#lib)
64. [lib/docs-renderer](#lib-docs-renderer)
65. [lib/docs-renderer/src](#lib-docs-renderer-src)
66. [lib/enrichment](#lib-enrichment)
67. [lib/enrichment/src](#lib-enrichment-src)
68. [lib/fakedata](#lib-fakedata)
69. [lib/fakedata/src](#lib-fakedata-src)
70. [lib/file-source](#lib-file-source)
71. [lib/file-source/src](#lib-file-source-src)
72. [lib/file-source/src/file_watcher](#lib-file-source-src-file_watcher)
73. [lib/file-source/src/file_watcher/tests](#lib-file-source-src-file_watcher-tests)
74. [lib/file-source-common](#lib-file-source-common)
75. [lib/file-source-common/src](#lib-file-source-common-src)
76. [lib/k8s-e2e-tests](#lib-k8s-e2e-tests)
77. [lib/k8s-e2e-tests/src](#lib-k8s-e2e-tests-src)
78. [lib/k8s-e2e-tests/tests](#lib-k8s-e2e-tests-tests)
79. [lib/k8s-test-framework](#lib-k8s-test-framework)
80. [lib/k8s-test-framework/src](#lib-k8s-test-framework-src)
81. [lib/loki-logproto](#lib-loki-logproto)
82. [lib/loki-logproto/proto](#lib-loki-logproto-proto)
83. [lib/loki-logproto/src](#lib-loki-logproto-src)
84. [lib/opentelemetry-proto](#lib-opentelemetry-proto)
85. [lib/opentelemetry-proto/src](#lib-opentelemetry-proto-src)
86. [lib/opentelemetry-proto/src/proto](#lib-opentelemetry-proto-src-proto)
87. [lib/opentelemetry-proto/src/proto/opentelemetry-proto](#lib-opentelemetry-proto-src-proto-opentelemetry-proto)
88. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry)
89. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector)
90. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/logs](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-logs)
91. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/logs/v1](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-logs-v1)
92. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/metrics](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-metrics)
93. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/metrics/v1](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-metrics-v1)
94. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/trace](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-trace)
95. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/trace/v1](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-trace-v1)
96. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/common](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-common)
97. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/common/v1](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-common-v1)
98. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto)
99. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/logs](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-logs)
100. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/logs/v1](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-logs-v1)
101. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/metrics](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-metrics)
102. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/metrics/v1](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-metrics-v1)
103. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/resource](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-resource)
104. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/resource/v1](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-resource-v1)
105. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/trace](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-trace)
106. [lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/trace/v1](#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-trace-v1)
107. [lib/prometheus-parser](#lib-prometheus-parser)
108. [lib/prometheus-parser/proto](#lib-prometheus-parser-proto)
109. [lib/prometheus-parser/src](#lib-prometheus-parser-src)
110. [lib/tracing-limit/benches](#lib-tracing-limit-benches)
111. [lib/tracing-limit](#lib-tracing-limit)
112. [lib/tracing-limit/examples](#lib-tracing-limit-examples)
113. [lib/tracing-limit/src](#lib-tracing-limit-src)
114. [lib/vector-api-client](#lib-vector-api-client)
115. [lib/vector-api-client/graphql](#lib-vector-api-client-graphql)
116. [lib/vector-api-client/graphql/queries](#lib-vector-api-client-graphql-queries)
117. [lib/vector-api-client/graphql/subscriptions](#lib-vector-api-client-graphql-subscriptions)
118. [lib/vector-api-client/src](#lib-vector-api-client-src)
119. [lib/vector-api-client/src/gql](#lib-vector-api-client-src-gql)
120. [lib/vector-api-client/src/test](#lib-vector-api-client-src-test)
121. [lib/vector-api-client/tests](#lib-vector-api-client-tests)
122. [lib/vector-api-client/tests/queries](#lib-vector-api-client-tests-queries)
123. [lib/vector-api-client/tests/subscriptions](#lib-vector-api-client-tests-subscriptions)
124. [lib/vector-buffers/benches](#lib-vector-buffers-benches)
125. [lib/vector-buffers](#lib-vector-buffers)
126. [lib/vector-buffers/examples](#lib-vector-buffers-examples)
127. [lib/vector-buffers/proptest-regressions](#lib-vector-buffers-proptest-regressions)
128. [lib/vector-buffers/proptest-regressions/topology](#lib-vector-buffers-proptest-regressions-topology)
129. [lib/vector-buffers/proptest-regressions/variants/disk_v2](#lib-vector-buffers-proptest-regressions-variants-disk_v2)
130. [lib/vector-buffers/proptest-regressions/variants/disk_v2/tests](#lib-vector-buffers-proptest-regressions-variants-disk_v2-tests)
131. [lib/vector-buffers/proptest-regressions/variants/disk_v2/tests/model](#lib-vector-buffers-proptest-regressions-variants-disk_v2-tests-model)
132. [lib/vector-buffers/proptest-regressions/variants](#lib-vector-buffers-proptest-regressions-variants)
133. [lib/vector-buffers/src](#lib-vector-buffers-src)
134. [lib/vector-buffers/src/test](#lib-vector-buffers-src-test)
135. [lib/vector-buffers/src/topology/channel](#lib-vector-buffers-src-topology-channel)
136. [lib/vector-buffers/src/topology](#lib-vector-buffers-src-topology)
137. [lib/vector-buffers/src/variants/disk_v2](#lib-vector-buffers-src-variants-disk_v2)
138. [lib/vector-buffers/src/variants/disk_v2/tests](#lib-vector-buffers-src-variants-disk_v2-tests)
139. [lib/vector-buffers/src/variants/disk_v2/tests/model](#lib-vector-buffers-src-variants-disk_v2-tests-model)
140. [lib/vector-buffers/src/variants](#lib-vector-buffers-src-variants)
141. [lib/vector-common](#lib-vector-common)
142. [lib/vector-common/shared](#lib-vector-common-shared)
143. [lib/vector-common/shared/src](#lib-vector-common-shared-src)
144. [lib/vector-common/src](#lib-vector-common-src)
145. [lib/vector-common/src/internal_event](#lib-vector-common-src-internal_event)
146. [lib/vector-config](#lib-vector-config)
147. [lib/vector-config/src/component](#lib-vector-config-src-component)
148. [lib/vector-config/src](#lib-vector-config-src)
149. [lib/vector-config/src/external](#lib-vector-config-src-external)
150. [lib/vector-config/src/schema](#lib-vector-config-src-schema)
151. [lib/vector-config/src/schema/parser](#lib-vector-config-src-schema-parser)
152. [lib/vector-config/src/schema/visitors](#lib-vector-config-src-schema-visitors)
153. [lib/vector-config/tests](#lib-vector-config-tests)
154. [lib/vector-config/tests/integration](#lib-vector-config-tests-integration)
155. [lib/vector-config-common](#lib-vector-config-common)
156. [lib/vector-config-common/src](#lib-vector-config-common-src)
157. [lib/vector-config-common/src/schema](#lib-vector-config-common-src-schema)
158. [lib/vector-config-macros](#lib-vector-config-macros)
159. [lib/vector-config-macros/src/ast](#lib-vector-config-macros-src-ast)
160. [lib/vector-config-macros/src](#lib-vector-config-macros-src)
161. [lib/vector-core/benches](#lib-vector-core-benches)
162. [lib/vector-core/benches/event](#lib-vector-core-benches-event)
163. [lib/vector-core](#lib-vector-core)
164. [lib/vector-core/proptest-regressions](#lib-vector-core-proptest-regressions)
165. [lib/vector-core/proptest-regressions/stream](#lib-vector-core-proptest-regressions-stream)
166. [lib/vector-core/proto](#lib-vector-core-proto)
167. [lib/vector-core/src/config](#lib-vector-core-src-config)
168. [lib/vector-core/src](#lib-vector-core-src)
169. [lib/vector-core/src/event](#lib-vector-core-src-event)
170. [lib/vector-core/src/event/lua](#lib-vector-core-src-event-lua)
171. [lib/vector-core/src/event/metric](#lib-vector-core-src-event-metric)
172. [lib/vector-core/src/event/test](#lib-vector-core-src-event-test)
173. [lib/vector-core/src/event/util](#lib-vector-core-src-event-util)
174. [lib/vector-core/src/event/util/log](#lib-vector-core-src-event-util-log)
175. [lib/vector-core/src/metrics](#lib-vector-core-src-metrics)
176. [lib/vector-core/src/metrics/tests](#lib-vector-core-src-metrics-tests)
177. [lib/vector-core/src/schema](#lib-vector-core-src-schema)
178. [lib/vector-core/src/source_sender](#lib-vector-core-src-source_sender)
179. [lib/vector-core/src/tls](#lib-vector-core-src-tls)
180. [lib/vector-core/src/transform](#lib-vector-core-src-transform)
181. [lib/vector-core/src/transform/runtime_transform](#lib-vector-core-src-transform-runtime_transform)
182. [lib/vector-core/tests/data](#lib-vector-core-tests-data)
183. [lib/vector-core/tests/data/fixtures](#lib-vector-core-tests-data-fixtures)
184. [lib/vector-core/tests/data/fixtures/log_event](#lib-vector-core-tests-data-fixtures-log_event)
185. [lib/vector-core/tests/data/fixtures/lookup](#lib-vector-core-tests-data-fixtures-lookup)
186. [lib/vector-core/tests](#lib-vector-core-tests)
187. [lib/vector-lib](#lib-vector-lib)
188. [lib/vector-lib/src](#lib-vector-lib-src)
189. [lib/vector-lookup](#lib-vector-lookup)
190. [lib/vector-lookup/src](#lib-vector-lookup-src)
191. [lib/vector-lookup/src/lookup_v2](#lib-vector-lookup-src-lookup_v2)
192. [lib/vector-lookup/tests](#lib-vector-lookup-tests)
193. [lib/vector-lookup/tests/fixtures](#lib-vector-lookup-tests-fixtures)
194. [lib/vector-lookup/tests/fixtures/lookup](#lib-vector-lookup-tests-fixtures-lookup)
195. [lib/vector-stream](#lib-vector-stream)
196. [lib/vector-stream/src/batcher](#lib-vector-stream-src-batcher)
197. [lib/vector-stream/src](#lib-vector-stream-src)
198. [lib/vector-tap](#lib-vector-tap)
199. [lib/vector-tap/src](#lib-vector-tap-src)
200. [lib/vector-top](#lib-vector-top)
201. [lib/vector-top/src](#lib-vector-top-src)
202. [lib/vector-vrl/cli](#lib-vector-vrl-cli)
203. [lib/vector-vrl/cli/src](#lib-vector-vrl-cli-src)
204. [lib/vector-vrl](#lib-vector-vrl)
205. [lib/vector-vrl/functions](#lib-vector-vrl-functions)
206. [lib/vector-vrl/functions/src](#lib-vector-vrl-functions-src)
207. [lib/vector-vrl/tests](#lib-vector-vrl-tests)
208. [lib/vector-vrl/tests/resources](#lib-vector-vrl-tests-resources)
209. [lib/vector-vrl/tests/src](#lib-vector-vrl-tests-src)
210. [lib/vector-vrl/tests/tests](#lib-vector-vrl-tests-tests)
211. [lib/vector-vrl/web-playground](#lib-vector-vrl-web-playground)
212. [lib/vector-vrl/web-playground/public](#lib-vector-vrl-web-playground-public)
213. [lib/vector-vrl/web-playground/src](#lib-vector-vrl-web-playground-src)
214. [licenses](#licenses)
215. [proto](#proto)
216. [proto/third-party](#proto-third-party)
217. [proto/third-party/google/api](#proto-third-party-google-api)
218. [proto/third-party/google](#proto-third-party-google)
219. [proto/third-party/google/protobuf](#proto-third-party-google-protobuf)
220. [proto/third-party/google/pubsub](#proto-third-party-google-pubsub)
221. [proto/third-party/google/pubsub/v1](#proto-third-party-google-pubsub-v1)
222. [proto/third-party/google/rpc](#proto-third-party-google-rpc)
223. [proto/vector](#proto-vector)
224. [regression/cases/datadog_agent_remap_blackhole/data](#regression-cases-datadog_agent_remap_blackhole-data)
225. [regression/cases/datadog_agent_remap_blackhole](#regression-cases-datadog_agent_remap_blackhole)
226. [regression/cases/datadog_agent_remap_blackhole_acks/data](#regression-cases-datadog_agent_remap_blackhole_acks-data)
227. [regression/cases/datadog_agent_remap_blackhole_acks](#regression-cases-datadog_agent_remap_blackhole_acks)
228. [regression/cases/datadog_agent_remap_datadog_logs/data](#regression-cases-datadog_agent_remap_datadog_logs-data)
229. [regression/cases/datadog_agent_remap_datadog_logs](#regression-cases-datadog_agent_remap_datadog_logs)
230. [regression/cases/datadog_agent_remap_datadog_logs_acks/data](#regression-cases-datadog_agent_remap_datadog_logs_acks-data)
231. [regression/cases/datadog_agent_remap_datadog_logs_acks](#regression-cases-datadog_agent_remap_datadog_logs_acks)
232. [regression/cases](#regression-cases)
233. [regression/cases/file_100_to_blackhole/data](#regression-cases-file_100_to_blackhole-data)
234. [regression/cases/file_100_to_blackhole](#regression-cases-file_100_to_blackhole)
235. [regression/cases/file_to_blackhole/data](#regression-cases-file_to_blackhole-data)
236. [regression/cases/file_to_blackhole](#regression-cases-file_to_blackhole)
237. [regression/cases/fluent_elasticsearch/data](#regression-cases-fluent_elasticsearch-data)
238. [regression/cases/fluent_elasticsearch](#regression-cases-fluent_elasticsearch)
239. [regression/cases/http_elasticsearch/data](#regression-cases-http_elasticsearch-data)
240. [regression/cases/http_elasticsearch](#regression-cases-http_elasticsearch)
241. [regression/cases/http_text_to_http_json/data](#regression-cases-http_text_to_http_json-data)
242. [regression/cases/http_text_to_http_json](#regression-cases-http_text_to_http_json)
243. [regression/cases/http_to_http_acks/data](#regression-cases-http_to_http_acks-data)
244. [regression/cases/http_to_http_acks](#regression-cases-http_to_http_acks)
245. [regression/cases/http_to_http_json/data](#regression-cases-http_to_http_json-data)
246. [regression/cases/http_to_http_json](#regression-cases-http_to_http_json)
247. [regression/cases/http_to_http_noack/data](#regression-cases-http_to_http_noack-data)
248. [regression/cases/http_to_http_noack](#regression-cases-http_to_http_noack)
249. [regression/cases/http_to_s3/data](#regression-cases-http_to_s3-data)
250. [regression/cases/http_to_s3](#regression-cases-http_to_s3)
251. [regression/cases/otlp_grpc_to_blackhole](#regression-cases-otlp_grpc_to_blackhole)
252. [regression/cases/otlp_http_to_blackhole](#regression-cases-otlp_http_to_blackhole)
253. [regression/cases/socket_to_socket_blackhole](#regression-cases-socket_to_socket_blackhole)
254. [regression/cases/splunk_hec_indexer_ack_blackhole/data](#regression-cases-splunk_hec_indexer_ack_blackhole-data)
255. [regression/cases/splunk_hec_indexer_ack_blackhole](#regression-cases-splunk_hec_indexer_ack_blackhole)
256. [regression/cases/splunk_hec_route_s3/data](#regression-cases-splunk_hec_route_s3-data)
257. [regression/cases/splunk_hec_route_s3](#regression-cases-splunk_hec_route_s3)
258. [regression/cases/splunk_hec_to_splunk_hec_logs_acks/data](#regression-cases-splunk_hec_to_splunk_hec_logs_acks-data)
259. [regression/cases/splunk_hec_to_splunk_hec_logs_acks](#regression-cases-splunk_hec_to_splunk_hec_logs_acks)
260. [regression/cases/splunk_hec_to_splunk_hec_logs_noack/data](#regression-cases-splunk_hec_to_splunk_hec_logs_noack-data)
261. [regression/cases/splunk_hec_to_splunk_hec_logs_noack](#regression-cases-splunk_hec_to_splunk_hec_logs_noack)
262. [regression/cases/syslog_humio_logs/data](#regression-cases-syslog_humio_logs-data)
263. [regression/cases/syslog_humio_logs](#regression-cases-syslog_humio_logs)
264. [regression/cases/syslog_log2metric_humio_metrics/data](#regression-cases-syslog_log2metric_humio_metrics-data)
265. [regression/cases/syslog_log2metric_humio_metrics](#regression-cases-syslog_log2metric_humio_metrics)
266. [regression/cases/syslog_log2metric_splunk_hec_metrics/data](#regression-cases-syslog_log2metric_splunk_hec_metrics-data)
267. [regression/cases/syslog_log2metric_splunk_hec_metrics](#regression-cases-syslog_log2metric_splunk_hec_metrics)
268. [regression/cases/syslog_log2metric_tag_cardinality_limit_blackhole/data](#regression-cases-syslog_log2metric_tag_cardinality_limit_blackhole-data)
269. [regression/cases/syslog_log2metric_tag_cardinality_limit_blackhole](#regression-cases-syslog_log2metric_tag_cardinality_limit_blackhole)
270. [regression/cases/syslog_loki](#regression-cases-syslog_loki)
271. [regression/cases/syslog_regex_logs2metric_ddmetrics/data](#regression-cases-syslog_regex_logs2metric_ddmetrics-data)
272. [regression/cases/syslog_regex_logs2metric_ddmetrics](#regression-cases-syslog_regex_logs2metric_ddmetrics)
273. [regression/cases/syslog_splunk_hec_logs/data](#regression-cases-syslog_splunk_hec_logs-data)
274. [regression/cases/syslog_splunk_hec_logs](#regression-cases-syslog_splunk_hec_logs)
275. [regression](#regression)
276. [rfcs/2020-04-04-2221-kubernetes-integration](#rfcs-2020-04-04-2221-kubernetes-integration)
277. [rfcs](#rfcs)
278. [rust-doc](#rust-doc)
279. [scripts/cross](#scripts-cross)
280. [scripts](#scripts)
281. [scripts/environment](#scripts-environment)
282. [scripts/util](#scripts-util)
283. [specs](#specs)
284. [src/api](#src-api)
285. [src/api/schema/components](#src-api-schema-components)
286. [src/api/schema](#src-api-schema)
287. [src/api/schema/events](#src-api-schema-events)
288. [src/api/schema/metrics](#src-api-schema-metrics)
289. [src/api/schema/metrics/sink](#src-api-schema-metrics-sink)
290. [src/api/schema/metrics/source](#src-api-schema-metrics-source)
291. [src/api/schema/metrics/transform](#src-api-schema-metrics-transform)
292. [src/aws](#src-aws)
293. [src/codecs/decoding](#src-codecs-decoding)
294. [src/codecs](#src-codecs)
295. [src/codecs/encoding](#src-codecs-encoding)
296. [src/common](#src-common)
297. [src/common/http](#src-common-http)
298. [src/components](#src-components)
299. [src/components/validation](#src-components-validation)
300. [src/components/validation/resources](#src-components-validation-resources)
301. [src/components/validation/runner](#src-components-validation-runner)
302. [src/components/validation/validators/component_spec](#src-components-validation-validators-component_spec)
303. [src/components/validation/validators](#src-components-validation-validators)
304. [src/conditions](#src-conditions)
305. [src/config](#src-config)
306. [src/config/loading](#src-config-loading)
307. [src/config/unit_test](#src-config-unit_test)
308. [src](#src)
309. [src/enrichment_tables](#src-enrichment_tables)
310. [src/enrichment_tables/memory](#src-enrichment_tables-memory)
311. [src/internal_events](#src-internal_events)
312. [src/internal_telemetry/allocations/allocator](#src-internal_telemetry-allocations-allocator)
313. [src/internal_telemetry/allocations](#src-internal_telemetry-allocations)
314. [src/internal_telemetry](#src-internal_telemetry)
315. [src/kubernetes](#src-kubernetes)
316. [src/proto](#src-proto)
317. [src/providers](#src-providers)
318. [src/secrets](#src-secrets)
319. [src/sinks/amqp](#src-sinks-amqp)
320. [src/sinks/appsignal](#src-sinks-appsignal)
321. [src/sinks/aws_cloudwatch_logs](#src-sinks-aws_cloudwatch_logs)
322. [src/sinks/aws_cloudwatch_metrics](#src-sinks-aws_cloudwatch_metrics)
323. [src/sinks/aws_kinesis](#src-sinks-aws_kinesis)
324. [src/sinks/aws_kinesis/firehose](#src-sinks-aws_kinesis-firehose)
325. [src/sinks/aws_kinesis/streams](#src-sinks-aws_kinesis-streams)
326. [src/sinks/aws_s3](#src-sinks-aws_s3)
327. [src/sinks/aws_s_s](#src-sinks-aws_s_s)
328. [src/sinks/aws_s_s/sns](#src-sinks-aws_s_s-sns)
329. [src/sinks/aws_s_s/sqs](#src-sinks-aws_s_s-sqs)
330. [src/sinks/axiom](#src-sinks-axiom)
331. [src/sinks/azure_blob](#src-sinks-azure_blob)
332. [src/sinks/azure_common](#src-sinks-azure_common)
333. [src/sinks/azure_monitor_logs](#src-sinks-azure_monitor_logs)
334. [src/sinks/blackhole](#src-sinks-blackhole)
335. [src/sinks/clickhouse](#src-sinks-clickhouse)
336. [src/sinks/console](#src-sinks-console)
337. [src/sinks/databend](#src-sinks-databend)
338. [src/sinks/datadog](#src-sinks-datadog)
339. [src/sinks/datadog/events](#src-sinks-datadog-events)
340. [src/sinks/datadog/logs](#src-sinks-datadog-logs)
341. [src/sinks/datadog/metrics](#src-sinks-datadog-metrics)
342. [src/sinks/datadog/traces/apm_stats](#src-sinks-datadog-traces-apm_stats)
343. [src/sinks/datadog/traces](#src-sinks-datadog-traces)
344. [src/sinks](#src-sinks)
345. [src/sinks/elasticsearch](#src-sinks-elasticsearch)
346. [src/sinks/file](#src-sinks-file)
347. [src/sinks/gcp](#src-sinks-gcp)
348. [src/sinks/gcp/stackdriver](#src-sinks-gcp-stackdriver)
349. [src/sinks/gcp/stackdriver/logs](#src-sinks-gcp-stackdriver-logs)
350. [src/sinks/gcp/stackdriver/metrics](#src-sinks-gcp-stackdriver-metrics)
351. [src/sinks/gcp_chronicle](#src-sinks-gcp_chronicle)
352. [src/sinks/gcs_common](#src-sinks-gcs_common)
353. [src/sinks/greptimedb](#src-sinks-greptimedb)
354. [src/sinks/greptimedb/logs](#src-sinks-greptimedb-logs)
355. [src/sinks/greptimedb/metrics](#src-sinks-greptimedb-metrics)
356. [src/sinks/honeycomb](#src-sinks-honeycomb)
357. [src/sinks/http](#src-sinks-http)
358. [src/sinks/humio](#src-sinks-humio)
359. [src/sinks/influxdb](#src-sinks-influxdb)
360. [src/sinks/kafka](#src-sinks-kafka)
361. [src/sinks/keep](#src-sinks-keep)
362. [src/sinks/loki](#src-sinks-loki)
363. [src/sinks/mqtt](#src-sinks-mqtt)
364. [src/sinks/nats](#src-sinks-nats)
365. [src/sinks/new_relic](#src-sinks-new_relic)
366. [src/sinks/opentelemetry](#src-sinks-opentelemetry)
367. [src/sinks/postgres](#src-sinks-postgres)
368. [src/sinks/prometheus](#src-sinks-prometheus)
369. [src/sinks/prometheus/remote_write](#src-sinks-prometheus-remote_write)
370. [src/sinks/pulsar](#src-sinks-pulsar)
371. [src/sinks/redis](#src-sinks-redis)
372. [src/sinks/s3_common](#src-sinks-s3_common)
373. [src/sinks/sematext](#src-sinks-sematext)
374. [src/sinks/splunk_hec/common](#src-sinks-splunk_hec-common)
375. [src/sinks/splunk_hec](#src-sinks-splunk_hec)
376. [src/sinks/splunk_hec/logs](#src-sinks-splunk_hec-logs)
377. [src/sinks/splunk_hec/metrics](#src-sinks-splunk_hec-metrics)
378. [src/sinks/statsd](#src-sinks-statsd)
379. [src/sinks/util/adaptive_concurrency](#src-sinks-util-adaptive_concurrency)
380. [src/sinks/util/buffer](#src-sinks-util-buffer)
381. [src/sinks/util/buffer/metrics](#src-sinks-util-buffer-metrics)
382. [src/sinks/util](#src-sinks-util)
383. [src/sinks/util/service](#src-sinks-util-service)
384. [src/sinks/util/service/net](#src-sinks-util-service-net)
385. [src/sinks/vector](#src-sinks-vector)
386. [src/sinks/webhdfs](#src-sinks-webhdfs)
387. [src/sinks/websocket](#src-sinks-websocket)
388. [src/sinks/websocket_server](#src-sinks-websocket_server)
389. [src/sources/apache_metrics](#src-sources-apache_metrics)
390. [src/sources/aws_ecs_metrics](#src-sources-aws_ecs_metrics)
391. [src/sources/aws_kinesis_firehose](#src-sources-aws_kinesis_firehose)
392. [src/sources/aws_s3](#src-sources-aws_s3)
393. [src/sources/aws_sqs](#src-sources-aws_sqs)
394. [src/sources/datadog_agent](#src-sources-datadog_agent)
395. [src/sources/dnstap](#src-sources-dnstap)
396. [src/sources](#src-sources)
397. [src/sources/docker_logs](#src-sources-docker_logs)
398. [src/sources/eventstoredb_metrics](#src-sources-eventstoredb_metrics)
399. [src/sources/exec](#src-sources-exec)
400. [src/sources/file_descriptors](#src-sources-file_descriptors)
401. [src/sources/fluent](#src-sources-fluent)
402. [src/sources/host_metrics](#src-sources-host_metrics)
403. [src/sources/http_client](#src-sources-http_client)
404. [src/sources/kubernetes_logs](#src-sources-kubernetes_logs)
405. [src/sources/kubernetes_logs/parser](#src-sources-kubernetes_logs-parser)
406. [src/sources/kubernetes_logs/transform_utils](#src-sources-kubernetes_logs-transform_utils)
407. [src/sources/mongodb_metrics](#src-sources-mongodb_metrics)
408. [src/sources/mqtt](#src-sources-mqtt)
409. [src/sources/nats](#src-sources-nats)
410. [src/sources/nginx_metrics](#src-sources-nginx_metrics)
411. [src/sources/okta](#src-sources-okta)
412. [src/sources/opentelemetry](#src-sources-opentelemetry)
413. [src/sources/prometheus](#src-sources-prometheus)
414. [src/sources/redis](#src-sources-redis)
415. [src/sources/socket](#src-sources-socket)
416. [src/sources/splunk_hec](#src-sources-splunk_hec)
417. [src/sources/statsd](#src-sources-statsd)
418. [src/sources/util](#src-sources-util)
419. [src/sources/util/grpc](#src-sources-util-grpc)
420. [src/sources/util/http](#src-sources-util-http)
421. [src/sources/util/net](#src-sources-util-net)
422. [src/sources/util/net/tcp](#src-sources-util-net-tcp)
423. [src/sources/vector](#src-sources-vector)
424. [src/sources/websocket](#src-sources-websocket)
425. [src/tap](#src-tap)
426. [src/test_util](#src-test_util)
427. [src/test_util/mock](#src-test_util-mock)
428. [src/test_util/mock/sinks](#src-test_util-mock-sinks)
429. [src/test_util/mock/sources](#src-test_util-mock-sources)
430. [src/test_util/mock/transforms](#src-test_util-mock-transforms)
431. [src/top](#src-top)
432. [src/topology](#src-topology)
433. [src/topology/test](#src-topology-test)
434. [src/transforms/dedupe](#src-transforms-dedupe)
435. [src/transforms](#src-transforms)
436. [src/transforms/exclusive_route](#src-transforms-exclusive_route)
437. [src/transforms/lua](#src-transforms-lua)
438. [src/transforms/lua/v1](#src-transforms-lua-v1)
439. [src/transforms/lua/v2](#src-transforms-lua-v2)
440. [src/transforms/reduce](#src-transforms-reduce)
441. [src/transforms/sample](#src-transforms-sample)
442. [src/transforms/tag_cardinality_limit](#src-transforms-tag_cardinality_limit)
443. [src/transforms/throttle](#src-transforms-throttle)
444. [src/transforms/window](#src-transforms-window)
445. [testing](#testing)
446. [testing/github-10430](#testing-github-10430)
447. [testing/github-10895](#testing-github-10895)
448. [testing/github-11039](#testing-github-11039)
449. [testing/github-11072](#testing-github-11072)
450. [testing/github-12069](#testing-github-12069)
451. [testing/github-20228](#testing-github-20228)
452. [tests/behavior/config](#tests-behavior-config)
453. [tests/behavior](#tests-behavior)
454. [tests/behavior/formats](#tests-behavior-formats)
455. [tests/behavior/secrets](#tests-behavior-secrets)
456. [tests/behavior/transforms](#tests-behavior-transforms)
457. [tests/config-dir](#tests-config-dir)
458. [tests/config-dir/globals](#tests-config-dir-globals)
459. [tests/config-dir/globals-duplicate](#tests-config-dir-globals-duplicate)
460. [tests/config-dir/ignore-unknown](#tests-config-dir-ignore-unknown)
461. [tests/data/adaptive-concurrency](#tests-data-adaptive-concurrency)
462. [tests/data/ca/certs](#tests-data-ca-certs)
463. [tests/data/ca](#tests-data-ca)
464. [tests/data/ca/intermediate_client/certs](#tests-data-ca-intermediate_client-certs)
465. [tests/data/ca/intermediate_client/csr](#tests-data-ca-intermediate_client-csr)
466. [tests/data/ca/intermediate_client](#tests-data-ca-intermediate_client)
467. [tests/data/ca/intermediate_client/newcerts](#tests-data-ca-intermediate_client-newcerts)
468. [tests/data/ca/intermediate_client/private](#tests-data-ca-intermediate_client-private)
469. [tests/data/ca/intermediate_server/certs](#tests-data-ca-intermediate_server-certs)
470. [tests/data/ca/intermediate_server/csr](#tests-data-ca-intermediate_server-csr)
471. [tests/data/ca/intermediate_server](#tests-data-ca-intermediate_server)
472. [tests/data/ca/intermediate_server/newcerts](#tests-data-ca-intermediate_server-newcerts)
473. [tests/data/ca/intermediate_server/private](#tests-data-ca-intermediate_server-private)
474. [tests/data/ca/newcerts](#tests-data-ca-newcerts)
475. [tests/data/ca/private](#tests-data-ca-private)
476. [tests/data/cmd/config](#tests-data-cmd-config)
477. [tests/data/cmd](#tests-data-cmd)
478. [tests/data](#tests-data)
479. [tests/data/postgresql-local-socket](#tests-data-postgresql-local-socket)
480. [tests/data/postgresql-local-socket-initdb](#tests-data-postgresql-local-socket-initdb)
481. [tests/data/protobuf](#tests-data-protobuf)
482. [tests/data/remap](#tests-data-remap)
483. [tests/data/secret-backends/directory-secrets](#tests-data-secret-backends-directory-secrets)
484. [tests/data/secret-backends](#tests-data-secret-backends)
485. [tests](#tests)
486. [tests/e2e/datadog](#tests-e2e-datadog)
487. [tests/e2e/datadog/logs](#tests-e2e-datadog-logs)
488. [tests/e2e/datadog/metrics](#tests-e2e-datadog-metrics)
489. [tests/e2e/datadog-logs/data](#tests-e2e-datadog-logs-data)
490. [tests/e2e/datadog-logs/data/logs.conf.d](#tests-e2e-datadog-logs-data-logs-conf-d)
491. [tests/e2e/datadog-logs](#tests-e2e-datadog-logs)
492. [tests/e2e/datadog-metrics/data](#tests-e2e-datadog-metrics-data)
493. [tests/e2e/datadog-metrics](#tests-e2e-datadog-metrics)
494. [tests/e2e/datadog-metrics/dogstatsd_client](#tests-e2e-datadog-metrics-dogstatsd_client)
495. [tests/e2e](#tests-e2e)
496. [tests/e2e/opentelemetry](#tests-e2e-opentelemetry)
497. [tests/e2e/opentelemetry/logs](#tests-e2e-opentelemetry-logs)
498. [tests/e2e/opentelemetry/metrics](#tests-e2e-opentelemetry-metrics)
499. [tests/e2e/opentelemetry-common](#tests-e2e-opentelemetry-common)
500. [tests/e2e/opentelemetry-logs](#tests-e2e-opentelemetry-logs)
501. [tests/e2e/opentelemetry-metrics](#tests-e2e-opentelemetry-metrics)
502. [tests/integration/amqp](#tests-integration-amqp)
503. [tests/integration/appsignal](#tests-integration-appsignal)
504. [tests/integration/aws](#tests-integration-aws)
505. [tests/integration/axiom](#tests-integration-axiom)
506. [tests/integration/azure](#tests-integration-azure)
507. [tests/integration/clickhouse](#tests-integration-clickhouse)
508. [tests/integration/databend/data](#tests-integration-databend-data)
509. [tests/integration/databend/data/miniodat/databend](#tests-integration-databend-data-miniodat-databend)
510. [tests/integration/databend/data/miniodat](#tests-integration-databend-data-miniodat)
511. [tests/integration/databend](#tests-integration-databend)
512. [tests/integration/datadog-agent](#tests-integration-datadog-agent)
513. [tests/integration/datadog-logs](#tests-integration-datadog-logs)
514. [tests/integration/datadog-metrics](#tests-integration-datadog-metrics)
515. [tests/integration/datadog-traces](#tests-integration-datadog-traces)
516. [tests/integration/dnstap/data](#tests-integration-dnstap-data)
517. [tests/integration/dnstap](#tests-integration-dnstap)
518. [tests/integration](#tests-integration)
519. [tests/integration/docker-logs](#tests-integration-docker-logs)
520. [tests/integration/elasticsearch](#tests-integration-elasticsearch)
521. [tests/integration/eventstoredb](#tests-integration-eventstoredb)
522. [tests/integration/fluent/data](#tests-integration-fluent-data)
523. [tests/integration/fluent](#tests-integration-fluent)
524. [tests/integration/gcp/config](#tests-integration-gcp-config)
525. [tests/integration/gcp](#tests-integration-gcp)
526. [tests/integration/greptimedb](#tests-integration-greptimedb)
527. [tests/integration/http-client/data/certs](#tests-integration-http-client-data-certs)
528. [tests/integration/http-client/data](#tests-integration-http-client-data)
529. [tests/integration/http-client/data/serve](#tests-integration-http-client-data-serve)
530. [tests/integration/http-client/data/serve/logs](#tests-integration-http-client-data-serve-logs)
531. [tests/integration/http-client/data/serve/metrics](#tests-integration-http-client-data-serve-metrics)
532. [tests/integration/http-client/data/serve/traces](#tests-integration-http-client-data-serve-traces)
533. [tests/integration/http-client](#tests-integration-http-client)
534. [tests/integration/humio](#tests-integration-humio)
535. [tests/integration/influxdb](#tests-integration-influxdb)
536. [tests/integration/kafka](#tests-integration-kafka)
537. [tests/integration/logstash/data](#tests-integration-logstash-data)
538. [tests/integration/logstash](#tests-integration-logstash)
539. [tests/integration/loki](#tests-integration-loki)
540. [tests/integration/mongodb](#tests-integration-mongodb)
541. [tests/integration/mqtt](#tests-integration-mqtt)
542. [tests/integration/nats/data](#tests-integration-nats-data)
543. [tests/integration/nats](#tests-integration-nats)
544. [tests/integration/nginx/data](#tests-integration-nginx-data)
545. [tests/integration/nginx](#tests-integration-nginx)
546. [tests/integration/opentelemetry](#tests-integration-opentelemetry)
547. [tests/integration/postgres/data](#tests-integration-postgres-data)
548. [tests/integration/postgres](#tests-integration-postgres)
549. [tests/integration/prometheus](#tests-integration-prometheus)
550. [tests/integration/pulsar](#tests-integration-pulsar)
551. [tests/integration/redis](#tests-integration-redis)
552. [tests/integration/shared/data](#tests-integration-shared-data)
553. [tests/integration/shared](#tests-integration-shared)
554. [tests/integration/shutdown](#tests-integration-shutdown)
555. [tests/integration/splunk](#tests-integration-splunk)
556. [tests/integration/webhdfs/data](#tests-integration-webhdfs-data)
557. [tests/integration/webhdfs](#tests-integration-webhdfs)
558. [tests/namespacing](#tests-namespacing)
559. [tests/namespacing/ignore-invalid](#tests-namespacing-ignore-invalid)
560. [tests/namespacing/ignore-invalid/foo](#tests-namespacing-ignore-invalid-foo)
561. [tests/namespacing/ignore-invalid/sinks](#tests-namespacing-ignore-invalid-sinks)
562. [tests/namespacing/ignore-invalid/sources](#tests-namespacing-ignore-invalid-sources)
563. [tests/namespacing/ignore-invalid/tests](#tests-namespacing-ignore-invalid-tests)
564. [tests/namespacing/ignore-invalid/transforms](#tests-namespacing-ignore-invalid-transforms)
565. [tests/namespacing/success](#tests-namespacing-success)
566. [tests/namespacing/success/sinks](#tests-namespacing-success-sinks)
567. [tests/namespacing/success/sources](#tests-namespacing-success-sources)
568. [tests/namespacing/success/tests](#tests-namespacing-success-tests)
569. [tests/namespacing/success/transforms](#tests-namespacing-success-transforms)
570. [tests/validation/components](#tests-validation-components)
571. [tests/validation/components/sinks](#tests-validation-components-sinks)
572. [tests/validation/components/sources](#tests-validation-components-sources)
573. [tests/validation](#tests-validation)
574. [tilt](#tilt)
575. [tutorials](#tutorials)
576. [tutorials/sinks](#tutorials-sinks)
577. [vdev](#vdev)
578. [vdev/src/commands/check](#vdev-src-commands-check)
579. [vdev/src/commands/compose_tests](#vdev-src-commands-compose_tests)
580. [vdev/src/commands](#vdev-src-commands)
581. [vdev/src/commands/e2e](#vdev-src-commands-e2e)
582. [vdev/src/commands/integration](#vdev-src-commands-integration)
583. [vdev/src/commands/meta](#vdev-src-commands-meta)
584. [vdev/src/commands/release](#vdev-src-commands-release)
585. [vdev/src](#vdev-src)
586. [vdev/src/testing](#vdev-src-testing)
587. [vdev/src/utils](#vdev-src-utils)
588. [website/assets/css](#website-assets-css)
589. [website/assets](#website-assets)
590. [website/assets/js](#website-assets-js)
591. [website/assets/sass](#website-assets-sass)
592. [website/content](#website-content)
593. [website/content/en/blog](#website-content-en-blog)
594. [website/content/en/community](#website-content-en-community)
595. [website/content/en/components](#website-content-en-components)
596. [website/content/en](#website-content-en)
597. [website/content/en/docs/administration](#website-content-en-docs-administration)
598. [website/content/en/docs/administration/optimization](#website-content-en-docs-administration-optimization)
599. [website/content/en/docs/architecture/data-model](#website-content-en-docs-architecture-data-model)
600. [website/content/en/docs/architecture](#website-content-en-docs-architecture)
601. [website/content/en/docs](#website-content-en-docs)
602. [website/content/en/docs/introduction](#website-content-en-docs-introduction)
603. [website/content/en/docs/reference/configuration](#website-content-en-docs-reference-configuration)
604. [website/content/en/docs/reference/configuration/sinks](#website-content-en-docs-reference-configuration-sinks)
605. [website/content/en/docs/reference/configuration/sources](#website-content-en-docs-reference-configuration-sources)
606. [website/content/en/docs/reference/configuration/transforms](#website-content-en-docs-reference-configuration-transforms)
607. [website/content/en/docs/reference](#website-content-en-docs-reference)
608. [website/content/en/docs/reference/vrl](#website-content-en-docs-reference-vrl)
609. [website/content/en/docs/setup/deployment](#website-content-en-docs-setup-deployment)
610. [website/content/en/docs/setup](#website-content-en-docs-setup)
611. [website/content/en/docs/setup/going-to-prod/arch](#website-content-en-docs-setup-going-to-prod-arch)
612. [website/content/en/docs/setup/going-to-prod](#website-content-en-docs-setup-going-to-prod)
613. [website/content/en/docs/setup/installation](#website-content-en-docs-setup-installation)
614. [website/content/en/docs/setup/installation/manual](#website-content-en-docs-setup-installation-manual)
615. [website/content/en/docs/setup/installation/operating-systems](#website-content-en-docs-setup-installation-operating-systems)
616. [website/content/en/docs/setup/installation/package-managers](#website-content-en-docs-setup-installation-package-managers)
617. [website/content/en/docs/setup/installation/platforms](#website-content-en-docs-setup-installation-platforms)
618. [website/content/en/download](#website-content-en-download)
619. [website/content/en/guides/advanced](#website-content-en-guides-advanced)
620. [website/content/en/guides/aws](#website-content-en-guides-aws)
621. [website/content/en/guides/developer](#website-content-en-guides-developer)
622. [website/content/en/guides](#website-content-en-guides)
623. [website/content/en/guides/getting-started](#website-content-en-guides-getting-started)
624. [website/content/en/guides/level-up](#website-content-en-guides-level-up)
625. [website/content/en/highlights](#website-content-en-highlights)
626. [website/content/en/releases](#website-content-en-releases)
627. [website/cue](#website-cue)
628. [website/cue/reference/administration](#website-cue-reference-administration)
629. [website/cue/reference/administration/interfaces](#website-cue-reference-administration-interfaces)
630. [website/cue/reference/administration/interfaces/role_implementations](#website-cue-reference-administration-interfaces-role_implementations)
631. [website/cue/reference/administration/operating_systems](#website-cue-reference-administration-operating_systems)
632. [website/cue/reference/administration/package_managers](#website-cue-reference-administration-package_managers)
633. [website/cue/reference/administration/roles](#website-cue-reference-administration-roles)
634. [website/cue/reference/administration/topologies](#website-cue-reference-administration-topologies)
635. [website/cue/reference/components](#website-cue-reference-components)
636. [website/cue/reference/components/generated](#website-cue-reference-components-generated)
637. [website/cue/reference/components/sinks](#website-cue-reference-components-sinks)
638. [website/cue/reference/components/sinks/generated](#website-cue-reference-components-sinks-generated)
639. [website/cue/reference/components/sources](#website-cue-reference-components-sources)
640. [website/cue/reference/components/sources/generated](#website-cue-reference-components-sources-generated)
641. [website/cue/reference/components/transforms](#website-cue-reference-components-transforms)
642. [website/cue/reference/components/transforms/generated](#website-cue-reference-components-transforms-generated)
643. [website/cue/reference/data_model](#website-cue-reference-data_model)
644. [website/cue/reference](#website-cue-reference)
645. [website/cue/reference/generated](#website-cue-reference-generated)
646. [website/cue/reference/releases](#website-cue-reference-releases)
647. [website/cue/reference/remap/concepts](#website-cue-reference-remap-concepts)
648. [website/cue/reference/remap](#website-cue-reference-remap)
649. [website/cue/reference/remap/errors](#website-cue-reference-remap-errors)
650. [website/cue/reference/remap/expressions](#website-cue-reference-remap-expressions)
651. [website/cue/reference/remap/features](#website-cue-reference-remap-features)
652. [website/cue/reference/remap/functions](#website-cue-reference-remap-functions)
653. [website/cue/reference/remap/literals](#website-cue-reference-remap-literals)
654. [website/cue/reference/remap/principles](#website-cue-reference-remap-principles)
655. [website/cue/reference/remap/syntax](#website-cue-reference-remap-syntax)
656. [website/cue/reference/services](#website-cue-reference-services)
657. [website/custom-headers](#website-custom-headers)
658. [website/data](#website-data)
659. [website](#website)
660. [website/layouts/_default/_markup](#website-layouts-_default-_markup)
661. [website/layouts/_default](#website-layouts-_default)
662. [website/layouts/blog](#website-layouts-blog)
663. [website/layouts/community](#website-layouts-community)
664. [website/layouts/components](#website-layouts-components)
665. [website/layouts](#website-layouts)
666. [website/layouts/docs](#website-layouts-docs)
667. [website/layouts/download](#website-layouts-download)
668. [website/layouts/guides](#website-layouts-guides)
669. [website/layouts/highlights](#website-layouts-highlights)
670. [website/layouts/partials/blog](#website-layouts-partials-blog)
671. [website/layouts/partials/community](#website-layouts-partials-community)
672. [website/layouts/partials/components](#website-layouts-partials-components)
673. [website/layouts/partials](#website-layouts-partials)
674. [website/layouts/partials/docs](#website-layouts-partials-docs)
675. [website/layouts/partials/download](#website-layouts-partials-download)
676. [website/layouts/partials/guides](#website-layouts-partials-guides)
677. [website/layouts/partials/guides/integrate](#website-layouts-partials-guides-integrate)
678. [website/layouts/partials/highlights](#website-layouts-partials-highlights)
679. [website/layouts/partials/home](#website-layouts-partials-home)
680. [website/layouts/partials/javascript](#website-layouts-partials-javascript)
681. [website/layouts/partials/navbar](#website-layouts-partials-navbar)
682. [website/layouts/partials/releases](#website-layouts-partials-releases)
683. [website/layouts/releases](#website-layouts-releases)
684. [website/layouts/shortcodes/administration](#website-layouts-shortcodes-administration)
685. [website/layouts/shortcodes/api](#website-layouts-shortcodes-api)
686. [website/layouts/shortcodes/cli](#website-layouts-shortcodes-cli)
687. [website/layouts/shortcodes/config](#website-layouts-shortcodes-config)
688. [website/layouts/shortcodes](#website-layouts-shortcodes)
689. [website/layouts/shortcodes/vrl](#website-layouts-shortcodes-vrl)
690. [website/layouts/shortcodes/vrl/errors](#website-layouts-shortcodes-vrl-errors)
691. [website/layouts/support](#website-layouts-support)
692. [website/reports](#website-reports)
693. [website/scripts](#website-scripts)
694. [website/static](#website-static)

---



# Chapter: benches/codecs {#benches-codecs}

# Documentation: codecs

**Path**: `benches/codecs`

## Purpose

Directory containing files related to codecs

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)
- `.txt`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.920935*


---



# Chapter: benches/dnstap {#benches-dnstap}

# Documentation: dnstap

**Path**: `benches/dnstap`

## Purpose

Directory containing files related to dnstap

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.931183*


---



# Chapter: benches {#benches}

# Documentation: benches

**Path**: `benches`

## Purpose

Benchmark tests

## Contents Overview

File types in this directory:
- `.rs`: 13 file(s)

---
*Generated on 2025-11-19T02:19:49.915031*


---



# Chapter: benches/lua_deps {#benches-lua_deps}

# Documentation: lua_deps

**Path**: `benches/lua_deps`

## Purpose

Directory containing files related to lua_deps

## Contents Overview

File types in this directory:
- `.lua`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.933519*


---



# Chapter: benches/transform {#benches-transform}

# Documentation: transform

**Path**: `benches/transform`

## Purpose

Directory containing files related to transform

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:49.937899*


---



# Chapter: changelog.d {#changelog-d}

# Documentation: changelog.d

**Path**: `changelog.d`

## Purpose

Directory containing files related to changelog.d

## Contents Overview

File types in this directory:
- `.md`: 14 file(s)

---
*Generated on 2025-11-19T02:19:49.947654*


---



# Chapter: config {#config}

# Documentation: config

**Path**: `config`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.953532*


---



# Chapter: config/examples {#config-examples}

# Documentation: examples

**Path**: `config/examples`

## Purpose

Example code and usage demonstrations

## Contents Overview

File types in this directory:
- `.yaml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.956991*


---



# Chapter: config/examples/namespacing {#config-examples-namespacing}

# Documentation: namespacing

**Path**: `config/examples/namespacing`

## Purpose

Directory containing files related to namespacing

## Contents Overview


---
*Generated on 2025-11-19T02:19:49.960279*


---



# Chapter: distribution/debian {#distribution-debian}

# Documentation: debian

**Path**: `distribution/debian`

## Purpose

Directory containing files related to debian

## Contents Overview


---
*Generated on 2025-11-19T02:19:49.970301*


---



# Chapter: distribution/debian/scripts {#distribution-debian-scripts}

# Documentation: scripts

**Path**: `distribution/debian/scripts`

## Purpose

Utility scripts

## Contents Overview

File types in this directory:
- `no-ext`: 2 file(s)

---
*Generated on 2025-11-19T02:19:49.973495*


---



# Chapter: distribution {#distribution}

# Documentation: distribution

**Path**: `distribution`

## Purpose

Directory containing files related to distribution

## Contents Overview

File types in this directory:
- `.sh`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.968022*


---



# Chapter: distribution/docker/alpine {#distribution-docker-alpine}

# Documentation: alpine

**Path**: `distribution/docker/alpine`

## Purpose

Directory containing files related to alpine

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.980634*


---



# Chapter: distribution/docker/debian {#distribution-docker-debian}

# Documentation: debian

**Path**: `distribution/docker/debian`

## Purpose

Directory containing files related to debian

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.982909*


---



# Chapter: distribution/docker/distroless-libc {#distribution-docker-distroless-libc}

# Documentation: distroless-libc

**Path**: `distribution/docker/distroless-libc`

## Purpose

Library code

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.985058*


---



# Chapter: distribution/docker/distroless-static {#distribution-docker-distroless-static}

# Documentation: distroless-static

**Path**: `distribution/docker/distroless-static`

## Purpose

Directory containing files related to distroless-static

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.987118*


---



# Chapter: distribution/docker {#distribution-docker}

# Documentation: docker

**Path**: `distribution/docker`

## Purpose

Directory containing files related to docker

## Contents Overview

File types in this directory:
- `.erb`: 1 file(s)
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.978057*


---



# Chapter: distribution/helm {#distribution-helm}

# Documentation: helm

**Path**: `distribution/helm`

## Purpose

Directory containing files related to helm

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.989076*


---



# Chapter: distribution/init.d {#distribution-init-d}

# Documentation: init.d

**Path**: `distribution/init.d`

## Purpose

Directory containing files related to init.d

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.991116*


---



# Chapter: distribution/kubernetes {#distribution-kubernetes}

# Documentation: kubernetes

**Path**: `distribution/kubernetes`

## Purpose

Directory containing files related to kubernetes

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.994665*


---



# Chapter: distribution/kubernetes/vector-agent {#distribution-kubernetes-vector-agent}

# Documentation: vector-agent

**Path**: `distribution/kubernetes/vector-agent`

## Purpose

Directory containing files related to vector-agent

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.997215*


---



# Chapter: distribution/kubernetes/vector-aggregator {#distribution-kubernetes-vector-aggregator}

# Documentation: vector-aggregator

**Path**: `distribution/kubernetes/vector-aggregator`

## Purpose

Directory containing files related to vector-aggregator

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:49.999852*


---



# Chapter: distribution/kubernetes/vector-stateless-aggregator {#distribution-kubernetes-vector-stateless-aggregator}

# Documentation: vector-stateless-aggregator

**Path**: `distribution/kubernetes/vector-stateless-aggregator`

## Purpose

Directory containing files related to vector-stateless-aggregator

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:50.001978*


---



# Chapter: distribution/msi {#distribution-msi}

# Documentation: msi

**Path**: `distribution/msi`

## Purpose

Directory containing files related to msi

## Contents Overview

File types in this directory:
- `.bat`: 1 file(s)
- `.sh`: 1 file(s)
- `.tmpl`: 1 file(s)

---
*Generated on 2025-11-19T02:19:50.004744*


---



# Chapter: distribution/rpm {#distribution-rpm}

# Documentation: rpm

**Path**: `distribution/rpm`

## Purpose

Directory containing files related to rpm

## Contents Overview

File types in this directory:
- `.spec`: 1 file(s)

---
*Generated on 2025-11-19T02:19:50.007773*


---



# Chapter: distribution/systemd {#distribution-systemd}

# Documentation: systemd

**Path**: `distribution/systemd`

## Purpose

Directory containing files related to systemd

## Contents Overview

File types in this directory:
- `.default`: 1 file(s)
- `.service`: 2 file(s)

---
*Generated on 2025-11-19T02:19:50.011489*


---



# Chapter: lib/codecs {#lib-codecs}

# Documentation: codecs

**Path**: `lib/codecs`

## Purpose

Directory containing files related to codecs

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:50.298896*


---



# Chapter: lib/codecs/src/common {#lib-codecs-src-common}

# Documentation: common

**Path**: `lib/codecs/src/common`

## Purpose

Directory containing files related to common

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:50.309795*


---



# Chapter: lib/codecs/src/decoding {#lib-codecs-src-decoding}

# Documentation: decoding

**Path**: `lib/codecs/src/decoding`

## Purpose

Directory containing files related to decoding

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:50.314484*


---



# Chapter: lib/codecs/src/decoding/format {#lib-codecs-src-decoding-format}

# Documentation: format

**Path**: `lib/codecs/src/decoding/format`

## Purpose

Directory containing files related to format

## Contents Overview

File types in this directory:
- `.rs`: 12 file(s)

---
*Generated on 2025-11-19T02:19:50.325691*


---



# Chapter: lib/codecs/src/decoding/framing {#lib-codecs-src-decoding-framing}

# Documentation: framing

**Path**: `lib/codecs/src/decoding/framing`

## Purpose

Directory containing files related to framing

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:50.337002*


---



# Chapter: lib/codecs/src {#lib-codecs-src}

# Documentation: src

**Path**: `lib/codecs/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:50.305420*


---



# Chapter: lib/codecs/src/encoding/chunking {#lib-codecs-src-encoding-chunking}

# Documentation: chunking

**Path**: `lib/codecs/src/encoding/chunking`

## Purpose

Directory containing files related to chunking

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:50.349716*


---



# Chapter: lib/codecs/src/encoding {#lib-codecs-src-encoding}

# Documentation: encoding

**Path**: `lib/codecs/src/encoding`

## Purpose

Directory containing files related to encoding

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:50.345545*


---



# Chapter: lib/codecs/src/encoding/format {#lib-codecs-src-encoding-format}

# Documentation: format

**Path**: `lib/codecs/src/encoding/format`

## Purpose

Directory containing files related to format

## Contents Overview

File types in this directory:
- `.rs`: 15 file(s)

---
*Generated on 2025-11-19T02:19:50.360538*


---



# Chapter: lib/codecs/src/encoding/framing {#lib-codecs-src-encoding-framing}

# Documentation: framing

**Path**: `lib/codecs/src/encoding/framing`

## Purpose

Directory containing files related to framing

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:50.372369*


---



# Chapter: lib/codecs/tests/bin {#lib-codecs-tests-bin}

# Documentation: bin

**Path**: `lib/codecs/tests/bin`

## Purpose

Binary/executable code

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:50.494364*


---



# Chapter: lib/codecs/tests/data/avro {#lib-codecs-tests-data-avro}

# Documentation: avro

**Path**: `lib/codecs/tests/data/avro`

## Purpose

Directory containing files related to avro

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:50.610645*


---



# Chapter: lib/codecs/tests/data/avro/generated {#lib-codecs-tests-data-avro-generated}

# Documentation: generated

**Path**: `lib/codecs/tests/data/avro/generated`

## Purpose

Directory containing files related to generated

## Contents Overview

File types in this directory:
- `.avro`: 6 file(s)
- `.avsc`: 18 file(s)

---
*Generated on 2025-11-19T02:19:50.628269*


---



# Chapter: lib/codecs/tests/data {#lib-codecs-tests-data}

# Documentation: data

**Path**: `lib/codecs/tests/data`

## Purpose

Directory containing files related to data

## Contents Overview


---
*Generated on 2025-11-19T02:19:50.605623*


---



# Chapter: lib/codecs/tests/data/native_encoding {#lib-codecs-tests-data-native_encoding}

# Documentation: native_encoding

**Path**: `lib/codecs/tests/data/native_encoding`

## Purpose

Directory containing files related to native_encoding

## Contents Overview

File types in this directory:
- `.cue`: 1 file(s)
- `.md`: 1 file(s)
- `.patch`: 2 file(s)

---
*Generated on 2025-11-19T02:19:50.740162*


---



# Chapter: lib/codecs/tests/data/native_encoding/json {#lib-codecs-tests-data-native_encoding-json}

# Documentation: json

**Path**: `lib/codecs/tests/data/native_encoding/json`

## Purpose

Directory containing files related to json

## Contents Overview

File types in this directory:
- `.json`: 1024 file(s)

---
*Generated on 2025-11-19T02:19:51.469565*


---



# Chapter: lib/codecs/tests/data/native_encoding/json/pre-v24 {#lib-codecs-tests-data-native_encoding-json-pre-v24}

# Documentation: pre-v24

**Path**: `lib/codecs/tests/data/native_encoding/json/pre-v24`

## Purpose

Directory containing files related to pre-v24

## Contents Overview

File types in this directory:
- `.json`: 1024 file(s)

---
*Generated on 2025-11-19T02:19:52.417538*


---



# Chapter: lib/codecs/tests/data/native_encoding/json/pre-v34 {#lib-codecs-tests-data-native_encoding-json-pre-v34}

# Documentation: pre-v34

**Path**: `lib/codecs/tests/data/native_encoding/json/pre-v34`

## Purpose

Directory containing files related to pre-v34

## Contents Overview

File types in this directory:
- `.json`: 1024 file(s)

---
*Generated on 2025-11-19T02:19:53.378093*


---



# Chapter: lib/codecs/tests/data/native_encoding/json/pre-v41 {#lib-codecs-tests-data-native_encoding-json-pre-v41}

# Documentation: pre-v41

**Path**: `lib/codecs/tests/data/native_encoding/json/pre-v41`

## Purpose

Directory containing files related to pre-v41

## Contents Overview

File types in this directory:
- `.json`: 1024 file(s)

---
*Generated on 2025-11-19T02:19:54.325002*


---



# Chapter: lib/codecs/tests/data/native_encoding/proto {#lib-codecs-tests-data-native_encoding-proto}

# Documentation: proto

**Path**: `lib/codecs/tests/data/native_encoding/proto`

## Purpose

Protocol buffer definitions

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.559195*


---



# Chapter: lib/codecs/tests/data/native_encoding/proto/pre-v24 {#lib-codecs-tests-data-native_encoding-proto-pre-v24}

# Documentation: pre-v24

**Path**: `lib/codecs/tests/data/native_encoding/proto/pre-v24`

## Purpose

Directory containing files related to pre-v24

## Contents Overview

File types in this directory:
- `.pb`: 38 file(s)

---
*Generated on 2025-11-19T02:19:54.585732*


---



# Chapter: lib/codecs/tests/data/native_encoding/proto/pre-v34 {#lib-codecs-tests-data-native_encoding-proto-pre-v34}

# Documentation: pre-v34

**Path**: `lib/codecs/tests/data/native_encoding/proto/pre-v34`

## Purpose

Directory containing files related to pre-v34

## Contents Overview

File types in this directory:
- `.pb`: 14 file(s)

---
*Generated on 2025-11-19T02:19:54.606164*


---



# Chapter: lib/codecs/tests/data/native_encoding/proto/pre-v41 {#lib-codecs-tests-data-native_encoding-proto-pre-v41}

# Documentation: pre-v41

**Path**: `lib/codecs/tests/data/native_encoding/proto/pre-v41`

## Purpose

Directory containing files related to pre-v41

## Contents Overview

File types in this directory:
- `.pb`: 17 file(s)

---
*Generated on 2025-11-19T02:19:54.622371*


---



# Chapter: lib/codecs/tests/data/protobuf {#lib-codecs-tests-data-protobuf}

# Documentation: protobuf

**Path**: `lib/codecs/tests/data/protobuf`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.632874*


---



# Chapter: lib/codecs/tests/data/protobuf/pbs {#lib-codecs-tests-data-protobuf-pbs}

# Documentation: pbs

**Path**: `lib/codecs/tests/data/protobuf/pbs`

## Purpose

Directory containing files related to pbs

## Contents Overview

File types in this directory:
- `.pb`: 1 file(s)
- `.txt`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.637111*


---



# Chapter: lib/codecs/tests/data/protobuf/protos {#lib-codecs-tests-data-protobuf-protos}

# Documentation: protos

**Path**: `lib/codecs/tests/data/protobuf/protos`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.proto`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.642415*


---



# Chapter: lib/codecs/tests/data/protobuf/protos/google {#lib-codecs-tests-data-protobuf-protos-google}

# Documentation: google

**Path**: `lib/codecs/tests/data/protobuf/protos/google`

## Purpose

Directory containing files related to google

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.647436*


---



# Chapter: lib/codecs/tests/data/protobuf/protos/google/protobuf {#lib-codecs-tests-data-protobuf-protos-google-protobuf}

# Documentation: protobuf

**Path**: `lib/codecs/tests/data/protobuf/protos/google/protobuf`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.651514*


---



# Chapter: lib/codecs/tests {#lib-codecs-tests}

# Documentation: tests

**Path**: `lib/codecs/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:50.490272*


---



# Chapter: lib/dnsmsg-parser/benches {#lib-dnsmsg-parser-benches}

# Documentation: benches

**Path**: `lib/dnsmsg-parser/benches`

## Purpose

Benchmark tests

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.661019*


---



# Chapter: lib/dnsmsg-parser {#lib-dnsmsg-parser}

# Documentation: dnsmsg-parser

**Path**: `lib/dnsmsg-parser`

## Purpose

Directory containing files related to dnsmsg-parser

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.657667*


---



# Chapter: lib/dnsmsg-parser/src {#lib-dnsmsg-parser-src}

# Documentation: src

**Path**: `lib/dnsmsg-parser/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:54.665849*


---



# Chapter: lib/dnstap-parser {#lib-dnstap-parser}

# Documentation: dnstap-parser

**Path**: `lib/dnstap-parser`

## Purpose

Directory containing files related to dnstap-parser

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.673237*


---



# Chapter: lib/dnstap-parser/proto {#lib-dnstap-parser-proto}

# Documentation: proto

**Path**: `lib/dnstap-parser/proto`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.676169*


---



# Chapter: lib/dnstap-parser/src {#lib-dnstap-parser-src}

# Documentation: src

**Path**: `lib/dnstap-parser/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:54.680482*


---



# Chapter: lib/dnstap-parser/src/vrl_functions {#lib-dnstap-parser-src-vrl_functions}

# Documentation: vrl_functions

**Path**: `lib/dnstap-parser/src/vrl_functions`

## Purpose

Directory containing files related to vrl_functions

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.685006*


---



# Chapter: lib {#lib}

# Documentation: lib

**Path**: `lib`

## Purpose

Library code

## Contents Overview


---
*Generated on 2025-11-19T02:19:50.188559*


---



# Chapter: lib/docs-renderer {#lib-docs-renderer}

# Documentation: docs-renderer

**Path**: `lib/docs-renderer`

## Purpose

Documentation files

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.688119*


---



# Chapter: lib/docs-renderer/src {#lib-docs-renderer-src}

# Documentation: src

**Path**: `lib/docs-renderer/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.691196*


---



# Chapter: lib/enrichment {#lib-enrichment}

# Documentation: enrichment

**Path**: `lib/enrichment`

## Purpose

Directory containing files related to enrichment

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.694928*


---



# Chapter: lib/enrichment/src {#lib-enrichment-src}

# Documentation: src

**Path**: `lib/enrichment/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:54.699801*


---



# Chapter: lib/fakedata {#lib-fakedata}

# Documentation: fakedata

**Path**: `lib/fakedata`

## Purpose

Directory containing files related to fakedata

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.704278*


---



# Chapter: lib/fakedata/src {#lib-fakedata-src}

# Documentation: src

**Path**: `lib/fakedata/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.707058*


---



# Chapter: lib/file-source {#lib-file-source}

# Documentation: file-source

**Path**: `lib/file-source`

## Purpose

Directory containing files related to file-source

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.711682*


---



# Chapter: lib/file-source/src {#lib-file-source-src}

# Documentation: src

**Path**: `lib/file-source/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:54.715957*


---



# Chapter: lib/file-source/src/file_watcher {#lib-file-source-src-file_watcher}

# Documentation: file_watcher

**Path**: `lib/file-source/src/file_watcher`

## Purpose

Directory containing files related to file_watcher

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.719368*


---



# Chapter: lib/file-source/src/file_watcher/tests {#lib-file-source-src-file_watcher-tests}

# Documentation: tests

**Path**: `lib/file-source/src/file_watcher/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:54.723305*


---



# Chapter: lib/file-source-common {#lib-file-source-common}

# Documentation: file-source-common

**Path**: `lib/file-source-common`

## Purpose

Directory containing files related to file-source-common

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.727886*


---



# Chapter: lib/file-source-common/src {#lib-file-source-common-src}

# Documentation: src

**Path**: `lib/file-source-common/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:54.732886*


---



# Chapter: lib/k8s-e2e-tests {#lib-k8s-e2e-tests}

# Documentation: k8s-e2e-tests

**Path**: `lib/k8s-e2e-tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.738367*


---



# Chapter: lib/k8s-e2e-tests/src {#lib-k8s-e2e-tests-src}

# Documentation: src

**Path**: `lib/k8s-e2e-tests/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.741812*


---



# Chapter: lib/k8s-e2e-tests/tests {#lib-k8s-e2e-tests-tests}

# Documentation: tests

**Path**: `lib/k8s-e2e-tests/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:54.746066*


---



# Chapter: lib/k8s-test-framework {#lib-k8s-test-framework}

# Documentation: k8s-test-framework

**Path**: `lib/k8s-test-framework`

## Purpose

Directory containing files related to k8s-test-framework

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.750541*


---



# Chapter: lib/k8s-test-framework/src {#lib-k8s-test-framework-src}

# Documentation: src

**Path**: `lib/k8s-test-framework/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 21 file(s)

---
*Generated on 2025-11-19T02:19:54.762177*


---



# Chapter: lib/loki-logproto {#lib-loki-logproto}

# Documentation: loki-logproto

**Path**: `lib/loki-logproto`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.771025*


---



# Chapter: lib/loki-logproto/proto {#lib-loki-logproto-proto}

# Documentation: proto

**Path**: `lib/loki-logproto/proto`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.proto`: 4 file(s)
- `no-ext`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.776171*


---



# Chapter: lib/loki-logproto/src {#lib-loki-logproto-src}

# Documentation: src

**Path**: `lib/loki-logproto/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.780083*


---



# Chapter: lib/opentelemetry-proto {#lib-opentelemetry-proto}

# Documentation: opentelemetry-proto

**Path**: `lib/opentelemetry-proto`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.791481*


---



# Chapter: lib/opentelemetry-proto/src {#lib-opentelemetry-proto-src}

# Documentation: src

**Path**: `lib/opentelemetry-proto/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:54.804381*


---



# Chapter: lib/opentelemetry-proto/src/proto {#lib-opentelemetry-proto-src-proto}

# Documentation: proto

**Path**: `lib/opentelemetry-proto/src/proto`

## Purpose

Protocol buffer definitions

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.816449*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto {#lib-opentelemetry-proto-src-proto-opentelemetry-proto}

# Documentation: opentelemetry-proto

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto`

## Purpose

Protocol buffer definitions

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.825698*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry}

# Documentation: opentelemetry

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry`

## Purpose

Directory containing files related to opentelemetry

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.833791*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector}

# Documentation: collector

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector`

## Purpose

Directory containing files related to collector

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.850466*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/logs {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-logs}

# Documentation: logs

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/logs`

## Purpose

Directory containing files related to logs

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.853874*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/logs/v1 {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-logs-v1}

# Documentation: v1

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/logs/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.857115*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/metrics {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-metrics}

# Documentation: metrics

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.860398*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/metrics/v1 {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-metrics-v1}

# Documentation: v1

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/metrics/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.863595*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/trace {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-trace}

# Documentation: trace

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/trace`

## Purpose

Directory containing files related to trace

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.867102*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/trace/v1 {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-collector-trace-v1}

# Documentation: v1

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/collector/trace/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.870211*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/common {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-common}

# Documentation: common

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/common`

## Purpose

Directory containing files related to common

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.873580*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/common/v1 {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-common-v1}

# Documentation: v1

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/common/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.876507*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto}

# Documentation: proto

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.844270*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/logs {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-logs}

# Documentation: logs

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/logs`

## Purpose

Directory containing files related to logs

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.880087*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/logs/v1 {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-logs-v1}

# Documentation: v1

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/logs/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.883238*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/metrics {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-metrics}

# Documentation: metrics

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.886383*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/metrics/v1 {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-metrics-v1}

# Documentation: v1

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/metrics/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.889138*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/resource {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-resource}

# Documentation: resource

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/resource`

## Purpose

Directory containing files related to resource

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.892496*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/resource/v1 {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-resource-v1}

# Documentation: v1

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/resource/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.896080*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/trace {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-trace}

# Documentation: trace

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/trace`

## Purpose

Directory containing files related to trace

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.899772*


---



# Chapter: lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/trace/v1 {#lib-opentelemetry-proto-src-proto-opentelemetry-proto-opentelemetry-proto-trace-v1}

# Documentation: v1

**Path**: `lib/opentelemetry-proto/src/proto/opentelemetry-proto/opentelemetry/proto/trace/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.903233*


---



# Chapter: lib/prometheus-parser {#lib-prometheus-parser}

# Documentation: prometheus-parser

**Path**: `lib/prometheus-parser`

## Purpose

Directory containing files related to prometheus-parser

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.908369*


---



# Chapter: lib/prometheus-parser/proto {#lib-prometheus-parser-proto}

# Documentation: proto

**Path**: `lib/prometheus-parser/proto`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.proto`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.911927*


---



# Chapter: lib/prometheus-parser/src {#lib-prometheus-parser-src}

# Documentation: src

**Path**: `lib/prometheus-parser/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.915703*


---



# Chapter: lib/tracing-limit/benches {#lib-tracing-limit-benches}

# Documentation: benches

**Path**: `lib/tracing-limit/benches`

## Purpose

Benchmark tests

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.925971*


---



# Chapter: lib/tracing-limit {#lib-tracing-limit}

# Documentation: tracing-limit

**Path**: `lib/tracing-limit`

## Purpose

Directory containing files related to tracing-limit

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.921861*


---



# Chapter: lib/tracing-limit/examples {#lib-tracing-limit-examples}

# Documentation: examples

**Path**: `lib/tracing-limit/examples`

## Purpose

Example code and usage demonstrations

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:54.930127*


---



# Chapter: lib/tracing-limit/src {#lib-tracing-limit-src}

# Documentation: src

**Path**: `lib/tracing-limit/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.933664*


---



# Chapter: lib/vector-api-client {#lib-vector-api-client}

# Documentation: vector-api-client

**Path**: `lib/vector-api-client`

## Purpose

Directory containing files related to vector-api-client

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.943841*


---



# Chapter: lib/vector-api-client/graphql {#lib-vector-api-client-graphql}

# Documentation: graphql

**Path**: `lib/vector-api-client/graphql`

## Purpose

Directory containing files related to graphql

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.950022*


---



# Chapter: lib/vector-api-client/graphql/queries {#lib-vector-api-client-graphql-queries}

# Documentation: queries

**Path**: `lib/vector-api-client/graphql/queries`

## Purpose

Directory containing files related to queries

## Contents Overview

File types in this directory:
- `.graphql`: 3 file(s)

---
*Generated on 2025-11-19T02:19:54.956024*


---



# Chapter: lib/vector-api-client/graphql/subscriptions {#lib-vector-api-client-graphql-subscriptions}

# Documentation: subscriptions

**Path**: `lib/vector-api-client/graphql/subscriptions`

## Purpose

Directory containing files related to subscriptions

## Contents Overview

File types in this directory:
- `.graphql`: 16 file(s)

---
*Generated on 2025-11-19T02:19:54.968972*


---



# Chapter: lib/vector-api-client/src {#lib-vector-api-client-src}

# Documentation: src

**Path**: `lib/vector-api-client/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:54.977410*


---



# Chapter: lib/vector-api-client/src/gql {#lib-vector-api-client-src-gql}

# Documentation: gql

**Path**: `lib/vector-api-client/src/gql`

## Purpose

Directory containing files related to gql

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:54.984824*


---



# Chapter: lib/vector-api-client/src/test {#lib-vector-api-client-src-test}

# Documentation: test

**Path**: `lib/vector-api-client/src/test`

## Purpose

Directory containing files related to test

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:54.990725*


---



# Chapter: lib/vector-api-client/tests {#lib-vector-api-client-tests}

# Documentation: tests

**Path**: `lib/vector-api-client/tests`

## Purpose

Test files and test utilities

## Contents Overview


---
*Generated on 2025-11-19T02:19:54.994752*


---



# Chapter: lib/vector-api-client/tests/queries {#lib-vector-api-client-tests-queries}

# Documentation: queries

**Path**: `lib/vector-api-client/tests/queries`

## Purpose

Directory containing files related to queries

## Contents Overview

File types in this directory:
- `.graphql`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.000176*


---



# Chapter: lib/vector-api-client/tests/subscriptions {#lib-vector-api-client-tests-subscriptions}

# Documentation: subscriptions

**Path**: `lib/vector-api-client/tests/subscriptions`

## Purpose

Directory containing files related to subscriptions

## Contents Overview

File types in this directory:
- `.graphql`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.004787*


---



# Chapter: lib/vector-buffers/benches {#lib-vector-buffers-benches}

# Documentation: benches

**Path**: `lib/vector-buffers/benches`

## Purpose

Benchmark tests

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:55.020867*


---



# Chapter: lib/vector-buffers {#lib-vector-buffers}

# Documentation: vector-buffers

**Path**: `lib/vector-buffers`

## Purpose

Directory containing files related to vector-buffers

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.016897*


---



# Chapter: lib/vector-buffers/examples {#lib-vector-buffers-examples}

# Documentation: examples

**Path**: `lib/vector-buffers/examples`

## Purpose

Example code and usage demonstrations

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.024522*


---



# Chapter: lib/vector-buffers/proptest-regressions {#lib-vector-buffers-proptest-regressions}

# Documentation: proptest-regressions

**Path**: `lib/vector-buffers/proptest-regressions`

## Purpose

Regression test cases

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.029797*


---



# Chapter: lib/vector-buffers/proptest-regressions/topology {#lib-vector-buffers-proptest-regressions-topology}

# Documentation: topology

**Path**: `lib/vector-buffers/proptest-regressions/topology`

## Purpose

Directory containing files related to topology

## Contents Overview

File types in this directory:
- `.txt`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.032622*


---



# Chapter: lib/vector-buffers/proptest-regressions/variants/disk_v2 {#lib-vector-buffers-proptest-regressions-variants-disk_v2}

# Documentation: disk_v2

**Path**: `lib/vector-buffers/proptest-regressions/variants/disk_v2`

## Purpose

Directory containing files related to disk_v2

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.042341*


---



# Chapter: lib/vector-buffers/proptest-regressions/variants/disk_v2/tests {#lib-vector-buffers-proptest-regressions-variants-disk_v2-tests}

# Documentation: tests

**Path**: `lib/vector-buffers/proptest-regressions/variants/disk_v2/tests`

## Purpose

Test files and test utilities

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.045680*


---



# Chapter: lib/vector-buffers/proptest-regressions/variants/disk_v2/tests/model {#lib-vector-buffers-proptest-regressions-variants-disk_v2-tests-model}

# Documentation: model

**Path**: `lib/vector-buffers/proptest-regressions/variants/disk_v2/tests/model`

## Purpose

Directory containing files related to model

## Contents Overview

File types in this directory:
- `.txt`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.049450*


---



# Chapter: lib/vector-buffers/proptest-regressions/variants {#lib-vector-buffers-proptest-regressions-variants}

# Documentation: variants

**Path**: `lib/vector-buffers/proptest-regressions/variants`

## Purpose

Directory containing files related to variants

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.038775*


---



# Chapter: lib/vector-buffers/src {#lib-vector-buffers-src}

# Documentation: src

**Path**: `lib/vector-buffers/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.060739*


---



# Chapter: lib/vector-buffers/src/test {#lib-vector-buffers-src-test}

# Documentation: test

**Path**: `lib/vector-buffers/src/test`

## Purpose

Directory containing files related to test

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.068224*


---



# Chapter: lib/vector-buffers/src/topology/channel {#lib-vector-buffers-src-topology-channel}

# Documentation: channel

**Path**: `lib/vector-buffers/src/topology/channel`

## Purpose

Directory containing files related to channel

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.083210*


---



# Chapter: lib/vector-buffers/src/topology {#lib-vector-buffers-src-topology}

# Documentation: topology

**Path**: `lib/vector-buffers/src/topology`

## Purpose

Directory containing files related to topology

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.075933*


---



# Chapter: lib/vector-buffers/src/variants/disk_v2 {#lib-vector-buffers-src-variants-disk_v2}

# Documentation: disk_v2

**Path**: `lib/vector-buffers/src/variants/disk_v2`

## Purpose

Directory containing files related to disk_v2

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:55.102066*


---



# Chapter: lib/vector-buffers/src/variants/disk_v2/tests {#lib-vector-buffers-src-variants-disk_v2-tests}

# Documentation: tests

**Path**: `lib/vector-buffers/src/variants/disk_v2/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:55.116789*


---



# Chapter: lib/vector-buffers/src/variants/disk_v2/tests/model {#lib-vector-buffers-src-variants-disk_v2-tests-model}

# Documentation: model

**Path**: `lib/vector-buffers/src/variants/disk_v2/tests/model`

## Purpose

Directory containing files related to model

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:55.129540*


---



# Chapter: lib/vector-buffers/src/variants {#lib-vector-buffers-src-variants}

# Documentation: variants

**Path**: `lib/vector-buffers/src/variants`

## Purpose

Directory containing files related to variants

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:55.091276*


---



# Chapter: lib/vector-common {#lib-vector-common}

# Documentation: vector-common

**Path**: `lib/vector-common`

## Purpose

Directory containing files related to vector-common

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.142175*


---



# Chapter: lib/vector-common/shared {#lib-vector-common-shared}

# Documentation: shared

**Path**: `lib/vector-common/shared`

## Purpose

Directory containing files related to shared

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.145448*


---



# Chapter: lib/vector-common/shared/src {#lib-vector-common-shared-src}

# Documentation: src

**Path**: `lib/vector-common/shared/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.148745*


---



# Chapter: lib/vector-common/src {#lib-vector-common-src}

# Documentation: src

**Path**: `lib/vector-common/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 14 file(s)

---
*Generated on 2025-11-19T02:19:55.160526*


---



# Chapter: lib/vector-common/src/internal_event {#lib-vector-common-src-internal_event}

# Documentation: internal_event

**Path**: `lib/vector-common/src/internal_event`

## Purpose

Directory containing files related to internal_event

## Contents Overview

File types in this directory:
- `.rs`: 11 file(s)

---
*Generated on 2025-11-19T02:19:55.174552*


---



# Chapter: lib/vector-config {#lib-vector-config}

# Documentation: vector-config

**Path**: `lib/vector-config`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.187452*


---



# Chapter: lib/vector-config/src/component {#lib-vector-config-src-component}

# Documentation: component

**Path**: `lib/vector-config/src/component`

## Purpose

Directory containing files related to component

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.207611*


---



# Chapter: lib/vector-config/src {#lib-vector-config-src}

# Documentation: src

**Path**: `lib/vector-config/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 10 file(s)

---
*Generated on 2025-11-19T02:19:55.199818*


---



# Chapter: lib/vector-config/src/external {#lib-vector-config-src-external}

# Documentation: external

**Path**: `lib/vector-config/src/external`

## Purpose

Directory containing files related to external

## Contents Overview

File types in this directory:
- `.rs`: 11 file(s)

---
*Generated on 2025-11-19T02:19:55.217520*


---



# Chapter: lib/vector-config/src/schema {#lib-vector-config-src-schema}

# Documentation: schema

**Path**: `lib/vector-config/src/schema`

## Purpose

Directory containing files related to schema

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:55.226290*


---



# Chapter: lib/vector-config/src/schema/parser {#lib-vector-config-src-schema-parser}

# Documentation: parser

**Path**: `lib/vector-config/src/schema/parser`

## Purpose

Directory containing files related to parser

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:55.232136*


---



# Chapter: lib/vector-config/src/schema/visitors {#lib-vector-config-src-schema-visitors}

# Documentation: visitors

**Path**: `lib/vector-config/src/schema/visitors`

## Purpose

Directory containing files related to visitors

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:55.241983*


---



# Chapter: lib/vector-config/tests {#lib-vector-config-tests}

# Documentation: tests

**Path**: `lib/vector-config/tests`

## Purpose

Test files and test utilities

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.248236*


---



# Chapter: lib/vector-config/tests/integration {#lib-vector-config-tests-integration}

# Documentation: integration

**Path**: `lib/vector-config/tests/integration`

## Purpose

Directory containing files related to integration

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.253173*


---



# Chapter: lib/vector-config-common {#lib-vector-config-common}

# Documentation: vector-config-common

**Path**: `lib/vector-config-common`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.259601*


---



# Chapter: lib/vector-config-common/src {#lib-vector-config-common-src}

# Documentation: src

**Path**: `lib/vector-config-common/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:55.266380*


---



# Chapter: lib/vector-config-common/src/schema {#lib-vector-config-common-src-schema}

# Documentation: schema

**Path**: `lib/vector-config-common/src/schema`

## Purpose

Directory containing files related to schema

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.274021*


---



# Chapter: lib/vector-config-macros {#lib-vector-config-macros}

# Documentation: vector-config-macros

**Path**: `lib/vector-config-macros`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.280383*


---



# Chapter: lib/vector-config-macros/src/ast {#lib-vector-config-macros-src-ast}

# Documentation: ast

**Path**: `lib/vector-config-macros/src/ast`

## Purpose

Directory containing files related to ast

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.294451*


---



# Chapter: lib/vector-config-macros/src {#lib-vector-config-macros-src}

# Documentation: src

**Path**: `lib/vector-config-macros/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.286974*


---



# Chapter: lib/vector-core/benches {#lib-vector-core-benches}

# Documentation: benches

**Path**: `lib/vector-core/benches`

## Purpose

Benchmark tests

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.319447*


---



# Chapter: lib/vector-core/benches/event {#lib-vector-core-benches-event}

# Documentation: event

**Path**: `lib/vector-core/benches/event`

## Purpose

Directory containing files related to event

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:55.323093*


---



# Chapter: lib/vector-core {#lib-vector-core}

# Documentation: vector-core

**Path**: `lib/vector-core`

## Purpose

Directory containing files related to vector-core

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)
- `.rs`: 1 file(s)
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.315305*


---



# Chapter: lib/vector-core/proptest-regressions {#lib-vector-core-proptest-regressions}

# Documentation: proptest-regressions

**Path**: `lib/vector-core/proptest-regressions`

## Purpose

Regression test cases

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.326695*


---



# Chapter: lib/vector-core/proptest-regressions/stream {#lib-vector-core-proptest-regressions-stream}

# Documentation: stream

**Path**: `lib/vector-core/proptest-regressions/stream`

## Purpose

Directory containing files related to stream

## Contents Overview

File types in this directory:
- `.txt`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.329387*


---



# Chapter: lib/vector-core/proto {#lib-vector-core-proto}

# Documentation: proto

**Path**: `lib/vector-core/proto`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.332330*


---



# Chapter: lib/vector-core/src/config {#lib-vector-core-src-config}

# Documentation: config

**Path**: `lib/vector-core/src/config`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:55.368653*


---



# Chapter: lib/vector-core/src {#lib-vector-core-src}

# Documentation: src

**Path**: `lib/vector-core/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 12 file(s)

---
*Generated on 2025-11-19T02:19:55.354355*


---



# Chapter: lib/vector-core/src/event {#lib-vector-core-src-event}

# Documentation: event

**Path**: `lib/vector-core/src/event`

## Purpose

Directory containing files related to event

## Contents Overview

File types in this directory:
- `.rs`: 12 file(s)

---
*Generated on 2025-11-19T02:19:55.384944*


---



# Chapter: lib/vector-core/src/event/lua {#lib-vector-core-src-event-lua}

# Documentation: lua

**Path**: `lib/vector-core/src/event/lua`

## Purpose

Directory containing files related to lua

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.399088*


---



# Chapter: lib/vector-core/src/event/metric {#lib-vector-core-src-event-metric}

# Documentation: metric

**Path**: `lib/vector-core/src/event/metric`

## Purpose

Directory containing files related to metric

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:55.407871*


---



# Chapter: lib/vector-core/src/event/test {#lib-vector-core-src-event-test}

# Documentation: test

**Path**: `lib/vector-core/src/event/test`

## Purpose

Directory containing files related to test

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.418523*


---



# Chapter: lib/vector-core/src/event/util {#lib-vector-core-src-event-util}

# Documentation: util

**Path**: `lib/vector-core/src/event/util`

## Purpose

Directory containing files related to util

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.425536*


---



# Chapter: lib/vector-core/src/event/util/log {#lib-vector-core-src-event-util-log}

# Documentation: log

**Path**: `lib/vector-core/src/event/util/log`

## Purpose

Directory containing files related to log

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:55.430224*


---



# Chapter: lib/vector-core/src/metrics {#lib-vector-core-src-metrics}

# Documentation: metrics

**Path**: `lib/vector-core/src/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:55.439614*


---



# Chapter: lib/vector-core/src/metrics/tests {#lib-vector-core-src-metrics-tests}

# Documentation: tests

**Path**: `lib/vector-core/src/metrics/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.448299*


---



# Chapter: lib/vector-core/src/schema {#lib-vector-core-src-schema}

# Documentation: schema

**Path**: `lib/vector-core/src/schema`

## Purpose

Directory containing files related to schema

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.453646*


---



# Chapter: lib/vector-core/src/source_sender {#lib-vector-core-src-source_sender}

# Documentation: source_sender

**Path**: `lib/vector-core/src/source_sender`

## Purpose

Directory containing files related to source_sender

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:55.461600*


---



# Chapter: lib/vector-core/src/tls {#lib-vector-core-src-tls}

# Documentation: tls

**Path**: `lib/vector-core/src/tls`

## Purpose

Directory containing files related to tls

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.469521*


---



# Chapter: lib/vector-core/src/transform {#lib-vector-core-src-transform}

# Documentation: transform

**Path**: `lib/vector-core/src/transform`

## Purpose

Directory containing files related to transform

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.475715*


---



# Chapter: lib/vector-core/src/transform/runtime_transform {#lib-vector-core-src-transform-runtime_transform}

# Documentation: runtime_transform

**Path**: `lib/vector-core/src/transform/runtime_transform`

## Purpose

Directory containing files related to runtime_transform

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:55.480527*


---



# Chapter: lib/vector-core/tests/data {#lib-vector-core-tests-data}

# Documentation: data

**Path**: `lib/vector-core/tests/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.crt`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.491800*


---



# Chapter: lib/vector-core/tests/data/fixtures {#lib-vector-core-tests-data-fixtures}

# Documentation: fixtures

**Path**: `lib/vector-core/tests/data/fixtures`

## Purpose

Directory containing files related to fixtures

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.497545*


---



# Chapter: lib/vector-core/tests/data/fixtures/log_event {#lib-vector-core-tests-data-fixtures-log_event}

# Documentation: log_event

**Path**: `lib/vector-core/tests/data/fixtures/log_event`

## Purpose

Directory containing files related to log_event

## Contents Overview

File types in this directory:
- `.json`: 2 file(s)

---
*Generated on 2025-11-19T02:19:55.502240*


---



# Chapter: lib/vector-core/tests/data/fixtures/lookup {#lib-vector-core-tests-data-fixtures-lookup}

# Documentation: lookup

**Path**: `lib/vector-core/tests/data/fixtures/lookup`

## Purpose

Directory containing files related to lookup

## Contents Overview

File types in this directory:
- `no-ext`: 10 file(s)

---
*Generated on 2025-11-19T02:19:55.512828*


---



# Chapter: lib/vector-core/tests {#lib-vector-core-tests}

# Documentation: tests

**Path**: `lib/vector-core/tests`

## Purpose

Test files and test utilities

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.486794*


---



# Chapter: lib/vector-lib {#lib-vector-lib}

# Documentation: vector-lib

**Path**: `lib/vector-lib`

## Purpose

Library code

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.518173*


---



# Chapter: lib/vector-lib/src {#lib-vector-lib-src}

# Documentation: src

**Path**: `lib/vector-lib/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.521215*


---



# Chapter: lib/vector-lookup {#lib-vector-lookup}

# Documentation: vector-lookup

**Path**: `lib/vector-lookup`

## Purpose

Directory containing files related to vector-lookup

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.528182*


---



# Chapter: lib/vector-lookup/src {#lib-vector-lookup-src}

# Documentation: src

**Path**: `lib/vector-lookup/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.534886*


---



# Chapter: lib/vector-lookup/src/lookup_v2 {#lib-vector-lookup-src-lookup_v2}

# Documentation: lookup_v2

**Path**: `lib/vector-lookup/src/lookup_v2`

## Purpose

Directory containing files related to lookup_v2

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:55.541984*


---



# Chapter: lib/vector-lookup/tests {#lib-vector-lookup-tests}

# Documentation: tests

**Path**: `lib/vector-lookup/tests`

## Purpose

Test files and test utilities

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.547527*


---



# Chapter: lib/vector-lookup/tests/fixtures {#lib-vector-lookup-tests-fixtures}

# Documentation: fixtures

**Path**: `lib/vector-lookup/tests/fixtures`

## Purpose

Directory containing files related to fixtures

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.550677*


---



# Chapter: lib/vector-lookup/tests/fixtures/lookup {#lib-vector-lookup-tests-fixtures-lookup}

# Documentation: lookup

**Path**: `lib/vector-lookup/tests/fixtures/lookup`

## Purpose

Directory containing files related to lookup

## Contents Overview

File types in this directory:
- `no-ext`: 11 file(s)

---
*Generated on 2025-11-19T02:19:55.560763*


---



# Chapter: lib/vector-stream {#lib-vector-stream}

# Documentation: vector-stream

**Path**: `lib/vector-stream`

## Purpose

Directory containing files related to vector-stream

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.567810*


---



# Chapter: lib/vector-stream/src/batcher {#lib-vector-stream-src-batcher}

# Documentation: batcher

**Path**: `lib/vector-stream/src/batcher`

## Purpose

Directory containing files related to batcher

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.582916*


---



# Chapter: lib/vector-stream/src {#lib-vector-stream-src}

# Documentation: src

**Path**: `lib/vector-stream/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:55.574674*


---



# Chapter: lib/vector-tap {#lib-vector-tap}

# Documentation: vector-tap

**Path**: `lib/vector-tap`

## Purpose

Directory containing files related to vector-tap

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.588147*


---



# Chapter: lib/vector-tap/src {#lib-vector-tap-src}

# Documentation: src

**Path**: `lib/vector-tap/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.593482*


---



# Chapter: lib/vector-top {#lib-vector-top}

# Documentation: vector-top

**Path**: `lib/vector-top`

## Purpose

Directory containing files related to vector-top

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.599126*


---



# Chapter: lib/vector-top/src {#lib-vector-top-src}

# Documentation: src

**Path**: `lib/vector-top/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.603943*


---



# Chapter: lib/vector-vrl/cli {#lib-vector-vrl-cli}

# Documentation: cli

**Path**: `lib/vector-vrl/cli`

## Purpose

Directory containing files related to cli

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.617338*


---



# Chapter: lib/vector-vrl/cli/src {#lib-vector-vrl-cli-src}

# Documentation: src

**Path**: `lib/vector-vrl/cli/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.620581*


---



# Chapter: lib/vector-vrl {#lib-vector-vrl}

# Documentation: vector-vrl

**Path**: `lib/vector-vrl`

## Purpose

Directory containing files related to vector-vrl

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.613668*


---



# Chapter: lib/vector-vrl/functions {#lib-vector-vrl-functions}

# Documentation: functions

**Path**: `lib/vector-vrl/functions`

## Purpose

Directory containing files related to functions

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.623598*


---



# Chapter: lib/vector-vrl/functions/src {#lib-vector-vrl-functions-src}

# Documentation: src

**Path**: `lib/vector-vrl/functions/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.628482*


---



# Chapter: lib/vector-vrl/tests {#lib-vector-vrl-tests}

# Documentation: tests

**Path**: `lib/vector-vrl/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.636451*


---



# Chapter: lib/vector-vrl/tests/resources {#lib-vector-vrl-tests-resources}

# Documentation: resources

**Path**: `lib/vector-vrl/tests/resources`

## Purpose

Directory containing files related to resources

## Contents Overview

File types in this directory:
- `.dat`: 1 file(s)
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.642234*


---



# Chapter: lib/vector-vrl/tests/src {#lib-vector-vrl-tests-src}

# Documentation: src

**Path**: `lib/vector-vrl/tests/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:55.652941*


---



# Chapter: lib/vector-vrl/tests/tests {#lib-vector-vrl-tests-tests}

# Documentation: tests

**Path**: `lib/vector-vrl/tests/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.vrl`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.656180*


---



# Chapter: lib/vector-vrl/web-playground {#lib-vector-vrl-web-playground}

# Documentation: web-playground

**Path**: `lib/vector-vrl/web-playground`

## Purpose

Directory containing files related to web-playground

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)
- `.rs`: 1 file(s)
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.662573*


---



# Chapter: lib/vector-vrl/web-playground/public {#lib-vector-vrl-web-playground-public}

# Documentation: public

**Path**: `lib/vector-vrl/web-playground/public`

## Purpose

Directory containing files related to public

## Contents Overview

File types in this directory:
- `.css`: 1 file(s)
- `.html`: 1 file(s)
- `.js`: 2 file(s)

---
*Generated on 2025-11-19T02:19:55.670483*


---



# Chapter: lib/vector-vrl/web-playground/src {#lib-vector-vrl-web-playground-src}

# Documentation: src

**Path**: `lib/vector-vrl/web-playground/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.674964*


---



# Chapter: licenses {#licenses}

# Documentation: licenses

**Path**: `licenses`

## Purpose

Directory containing files related to licenses

## Contents Overview

File types in this directory:
- `.0`: 4 file(s)
- `no-ext`: 8 file(s)

---
*Generated on 2025-11-19T02:19:55.685111*


---



# Chapter: proto {#proto}

# Documentation: proto

**Path**: `proto`

## Purpose

Protocol buffer definitions

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.697099*


---



# Chapter: proto/third-party {#proto-third-party}

# Documentation: third-party

**Path**: `proto/third-party`

## Purpose

Directory containing files related to third-party

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.701795*


---



# Chapter: proto/third-party/google/api {#proto-third-party-google-api}

# Documentation: api

**Path**: `proto/third-party/google/api`

## Purpose

Directory containing files related to api

## Contents Overview

File types in this directory:
- `.proto`: 5 file(s)

---
*Generated on 2025-11-19T02:19:55.714409*


---



# Chapter: proto/third-party/google {#proto-third-party-google}

# Documentation: google

**Path**: `proto/third-party/google`

## Purpose

Directory containing files related to google

## Contents Overview

File types in this directory:
- `.txt`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.708515*


---



# Chapter: proto/third-party/google/protobuf {#proto-third-party-google-protobuf}

# Documentation: protobuf

**Path**: `proto/third-party/google/protobuf`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.proto`: 4 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.723701*


---



# Chapter: proto/third-party/google/pubsub {#proto-third-party-google-pubsub}

# Documentation: pubsub

**Path**: `proto/third-party/google/pubsub`

## Purpose

Directory containing files related to pubsub

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.728835*


---



# Chapter: proto/third-party/google/pubsub/v1 {#proto-third-party-google-pubsub-v1}

# Documentation: v1

**Path**: `proto/third-party/google/pubsub/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.731910*


---



# Chapter: proto/third-party/google/rpc {#proto-third-party-google-rpc}

# Documentation: rpc

**Path**: `proto/third-party/google/rpc`

## Purpose

Directory containing files related to rpc

## Contents Overview

File types in this directory:
- `.proto`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.735553*


---



# Chapter: proto/vector {#proto-vector}

# Documentation: vector

**Path**: `proto/vector`

## Purpose

Directory containing files related to vector

## Contents Overview

File types in this directory:
- `.proto`: 4 file(s)

---
*Generated on 2025-11-19T02:19:55.741518*


---



# Chapter: regression/cases/datadog_agent_remap_blackhole/data {#regression-cases-datadog_agent_remap_blackhole-data}

# Documentation: data

**Path**: `regression/cases/datadog_agent_remap_blackhole/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.840468*


---



# Chapter: regression/cases/datadog_agent_remap_blackhole {#regression-cases-datadog_agent_remap_blackhole}

# Documentation: datadog_agent_remap_blackhole

**Path**: `regression/cases/datadog_agent_remap_blackhole`

## Purpose

Directory containing files related to datadog_agent_remap_blackhole

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.836859*


---



# Chapter: regression/cases/datadog_agent_remap_blackhole_acks/data {#regression-cases-datadog_agent_remap_blackhole_acks-data}

# Documentation: data

**Path**: `regression/cases/datadog_agent_remap_blackhole_acks/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.847090*


---



# Chapter: regression/cases/datadog_agent_remap_blackhole_acks {#regression-cases-datadog_agent_remap_blackhole_acks}

# Documentation: datadog_agent_remap_blackhole_acks

**Path**: `regression/cases/datadog_agent_remap_blackhole_acks`

## Purpose

Directory containing files related to datadog_agent_remap_blackhole_acks

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.844714*


---



# Chapter: regression/cases/datadog_agent_remap_datadog_logs/data {#regression-cases-datadog_agent_remap_datadog_logs-data}

# Documentation: data

**Path**: `regression/cases/datadog_agent_remap_datadog_logs/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.853775*


---



# Chapter: regression/cases/datadog_agent_remap_datadog_logs {#regression-cases-datadog_agent_remap_datadog_logs}

# Documentation: datadog_agent_remap_datadog_logs

**Path**: `regression/cases/datadog_agent_remap_datadog_logs`

## Purpose

Directory containing files related to datadog_agent_remap_datadog_logs

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.850981*


---



# Chapter: regression/cases/datadog_agent_remap_datadog_logs_acks/data {#regression-cases-datadog_agent_remap_datadog_logs_acks-data}

# Documentation: data

**Path**: `regression/cases/datadog_agent_remap_datadog_logs_acks/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.861302*


---



# Chapter: regression/cases/datadog_agent_remap_datadog_logs_acks {#regression-cases-datadog_agent_remap_datadog_logs_acks}

# Documentation: datadog_agent_remap_datadog_logs_acks

**Path**: `regression/cases/datadog_agent_remap_datadog_logs_acks`

## Purpose

Directory containing files related to datadog_agent_remap_datadog_logs_acks

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.858593*


---



# Chapter: regression/cases {#regression-cases}

# Documentation: cases

**Path**: `regression/cases`

## Purpose

Test case definitions

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.831729*


---



# Chapter: regression/cases/file_100_to_blackhole/data {#regression-cases-file_100_to_blackhole-data}

# Documentation: data

**Path**: `regression/cases/file_100_to_blackhole/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.869801*


---



# Chapter: regression/cases/file_100_to_blackhole {#regression-cases-file_100_to_blackhole}

# Documentation: file_100_to_blackhole

**Path**: `regression/cases/file_100_to_blackhole`

## Purpose

Directory containing files related to file_100_to_blackhole

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.866997*


---



# Chapter: regression/cases/file_to_blackhole/data {#regression-cases-file_to_blackhole-data}

# Documentation: data

**Path**: `regression/cases/file_to_blackhole/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.877077*


---



# Chapter: regression/cases/file_to_blackhole {#regression-cases-file_to_blackhole}

# Documentation: file_to_blackhole

**Path**: `regression/cases/file_to_blackhole`

## Purpose

Directory containing files related to file_to_blackhole

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.873891*


---



# Chapter: regression/cases/fluent_elasticsearch/data {#regression-cases-fluent_elasticsearch-data}

# Documentation: data

**Path**: `regression/cases/fluent_elasticsearch/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.883913*


---



# Chapter: regression/cases/fluent_elasticsearch {#regression-cases-fluent_elasticsearch}

# Documentation: fluent_elasticsearch

**Path**: `regression/cases/fluent_elasticsearch`

## Purpose

Directory containing files related to fluent_elasticsearch

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.881599*


---



# Chapter: regression/cases/http_elasticsearch/data {#regression-cases-http_elasticsearch-data}

# Documentation: data

**Path**: `regression/cases/http_elasticsearch/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.892960*


---



# Chapter: regression/cases/http_elasticsearch {#regression-cases-http_elasticsearch}

# Documentation: http_elasticsearch

**Path**: `regression/cases/http_elasticsearch`

## Purpose

Directory containing files related to http_elasticsearch

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.889061*


---



# Chapter: regression/cases/http_text_to_http_json/data {#regression-cases-http_text_to_http_json-data}

# Documentation: data

**Path**: `regression/cases/http_text_to_http_json/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.900109*


---



# Chapter: regression/cases/http_text_to_http_json {#regression-cases-http_text_to_http_json}

# Documentation: http_text_to_http_json

**Path**: `regression/cases/http_text_to_http_json`

## Purpose

Directory containing files related to http_text_to_http_json

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.897083*


---



# Chapter: regression/cases/http_to_http_acks/data {#regression-cases-http_to_http_acks-data}

# Documentation: data

**Path**: `regression/cases/http_to_http_acks/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.907688*


---



# Chapter: regression/cases/http_to_http_acks {#regression-cases-http_to_http_acks}

# Documentation: http_to_http_acks

**Path**: `regression/cases/http_to_http_acks`

## Purpose

Directory containing files related to http_to_http_acks

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.904722*


---



# Chapter: regression/cases/http_to_http_json/data {#regression-cases-http_to_http_json-data}

# Documentation: data

**Path**: `regression/cases/http_to_http_json/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.915630*


---



# Chapter: regression/cases/http_to_http_json {#regression-cases-http_to_http_json}

# Documentation: http_to_http_json

**Path**: `regression/cases/http_to_http_json`

## Purpose

Directory containing files related to http_to_http_json

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.911705*


---



# Chapter: regression/cases/http_to_http_noack/data {#regression-cases-http_to_http_noack-data}

# Documentation: data

**Path**: `regression/cases/http_to_http_noack/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.923186*


---



# Chapter: regression/cases/http_to_http_noack {#regression-cases-http_to_http_noack}

# Documentation: http_to_http_noack

**Path**: `regression/cases/http_to_http_noack`

## Purpose

Directory containing files related to http_to_http_noack

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.920320*


---



# Chapter: regression/cases/http_to_s3/data {#regression-cases-http_to_s3-data}

# Documentation: data

**Path**: `regression/cases/http_to_s3/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.931123*


---



# Chapter: regression/cases/http_to_s3 {#regression-cases-http_to_s3}

# Documentation: http_to_s3

**Path**: `regression/cases/http_to_s3`

## Purpose

Directory containing files related to http_to_s3

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.927681*


---



# Chapter: regression/cases/otlp_grpc_to_blackhole {#regression-cases-otlp_grpc_to_blackhole}

# Documentation: otlp_grpc_to_blackhole

**Path**: `regression/cases/otlp_grpc_to_blackhole`

## Purpose

Directory containing files related to otlp_grpc_to_blackhole

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.934699*


---



# Chapter: regression/cases/otlp_http_to_blackhole {#regression-cases-otlp_http_to_blackhole}

# Documentation: otlp_http_to_blackhole

**Path**: `regression/cases/otlp_http_to_blackhole`

## Purpose

Directory containing files related to otlp_http_to_blackhole

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.939196*


---



# Chapter: regression/cases/socket_to_socket_blackhole {#regression-cases-socket_to_socket_blackhole}

# Documentation: socket_to_socket_blackhole

**Path**: `regression/cases/socket_to_socket_blackhole`

## Purpose

Directory containing files related to socket_to_socket_blackhole

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.942866*


---



# Chapter: regression/cases/splunk_hec_indexer_ack_blackhole/data {#regression-cases-splunk_hec_indexer_ack_blackhole-data}

# Documentation: data

**Path**: `regression/cases/splunk_hec_indexer_ack_blackhole/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.949979*


---



# Chapter: regression/cases/splunk_hec_indexer_ack_blackhole {#regression-cases-splunk_hec_indexer_ack_blackhole}

# Documentation: splunk_hec_indexer_ack_blackhole

**Path**: `regression/cases/splunk_hec_indexer_ack_blackhole`

## Purpose

Directory containing files related to splunk_hec_indexer_ack_blackhole

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.947143*


---



# Chapter: regression/cases/splunk_hec_route_s3/data {#regression-cases-splunk_hec_route_s3-data}

# Documentation: data

**Path**: `regression/cases/splunk_hec_route_s3/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.956833*


---



# Chapter: regression/cases/splunk_hec_route_s3 {#regression-cases-splunk_hec_route_s3}

# Documentation: splunk_hec_route_s3

**Path**: `regression/cases/splunk_hec_route_s3`

## Purpose

Directory containing files related to splunk_hec_route_s3

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.954549*


---



# Chapter: regression/cases/splunk_hec_to_splunk_hec_logs_acks/data {#regression-cases-splunk_hec_to_splunk_hec_logs_acks-data}

# Documentation: data

**Path**: `regression/cases/splunk_hec_to_splunk_hec_logs_acks/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.965508*


---



# Chapter: regression/cases/splunk_hec_to_splunk_hec_logs_acks {#regression-cases-splunk_hec_to_splunk_hec_logs_acks}

# Documentation: splunk_hec_to_splunk_hec_logs_acks

**Path**: `regression/cases/splunk_hec_to_splunk_hec_logs_acks`

## Purpose

Directory containing files related to splunk_hec_to_splunk_hec_logs_acks

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.962229*


---



# Chapter: regression/cases/splunk_hec_to_splunk_hec_logs_noack/data {#regression-cases-splunk_hec_to_splunk_hec_logs_noack-data}

# Documentation: data

**Path**: `regression/cases/splunk_hec_to_splunk_hec_logs_noack/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.973297*


---



# Chapter: regression/cases/splunk_hec_to_splunk_hec_logs_noack {#regression-cases-splunk_hec_to_splunk_hec_logs_noack}

# Documentation: splunk_hec_to_splunk_hec_logs_noack

**Path**: `regression/cases/splunk_hec_to_splunk_hec_logs_noack`

## Purpose

Directory containing files related to splunk_hec_to_splunk_hec_logs_noack

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.970460*


---



# Chapter: regression/cases/syslog_humio_logs/data {#regression-cases-syslog_humio_logs-data}

# Documentation: data

**Path**: `regression/cases/syslog_humio_logs/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.981473*


---



# Chapter: regression/cases/syslog_humio_logs {#regression-cases-syslog_humio_logs}

# Documentation: syslog_humio_logs

**Path**: `regression/cases/syslog_humio_logs`

## Purpose

Directory containing files related to syslog_humio_logs

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.978019*


---



# Chapter: regression/cases/syslog_log2metric_humio_metrics/data {#regression-cases-syslog_log2metric_humio_metrics-data}

# Documentation: data

**Path**: `regression/cases/syslog_log2metric_humio_metrics/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.989662*


---



# Chapter: regression/cases/syslog_log2metric_humio_metrics {#regression-cases-syslog_log2metric_humio_metrics}

# Documentation: syslog_log2metric_humio_metrics

**Path**: `regression/cases/syslog_log2metric_humio_metrics`

## Purpose

Directory containing files related to syslog_log2metric_humio_metrics

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.986424*


---



# Chapter: regression/cases/syslog_log2metric_splunk_hec_metrics/data {#regression-cases-syslog_log2metric_splunk_hec_metrics-data}

# Documentation: data

**Path**: `regression/cases/syslog_log2metric_splunk_hec_metrics/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.996528*


---



# Chapter: regression/cases/syslog_log2metric_splunk_hec_metrics {#regression-cases-syslog_log2metric_splunk_hec_metrics}

# Documentation: syslog_log2metric_splunk_hec_metrics

**Path**: `regression/cases/syslog_log2metric_splunk_hec_metrics`

## Purpose

Directory containing files related to syslog_log2metric_splunk_hec_metrics

## Contents Overview


---
*Generated on 2025-11-19T02:19:55.993988*


---



# Chapter: regression/cases/syslog_log2metric_tag_cardinality_limit_blackhole/data {#regression-cases-syslog_log2metric_tag_cardinality_limit_blackhole-data}

# Documentation: data

**Path**: `regression/cases/syslog_log2metric_tag_cardinality_limit_blackhole/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.004191*


---



# Chapter: regression/cases/syslog_log2metric_tag_cardinality_limit_blackhole {#regression-cases-syslog_log2metric_tag_cardinality_limit_blackhole}

# Documentation: syslog_log2metric_tag_cardinality_limit_blackhole

**Path**: `regression/cases/syslog_log2metric_tag_cardinality_limit_blackhole`

## Purpose

Directory containing files related to syslog_log2metric_tag_cardinality_limit_blackhole

## Contents Overview


---
*Generated on 2025-11-19T02:19:56.001274*


---



# Chapter: regression/cases/syslog_loki {#regression-cases-syslog_loki}

# Documentation: syslog_loki

**Path**: `regression/cases/syslog_loki`

## Purpose

Directory containing files related to syslog_loki

## Contents Overview


---
*Generated on 2025-11-19T02:19:56.008972*


---



# Chapter: regression/cases/syslog_regex_logs2metric_ddmetrics/data {#regression-cases-syslog_regex_logs2metric_ddmetrics-data}

# Documentation: data

**Path**: `regression/cases/syslog_regex_logs2metric_ddmetrics/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.017713*


---



# Chapter: regression/cases/syslog_regex_logs2metric_ddmetrics {#regression-cases-syslog_regex_logs2metric_ddmetrics}

# Documentation: syslog_regex_logs2metric_ddmetrics

**Path**: `regression/cases/syslog_regex_logs2metric_ddmetrics`

## Purpose

Directory containing files related to syslog_regex_logs2metric_ddmetrics

## Contents Overview


---
*Generated on 2025-11-19T02:19:56.013614*


---



# Chapter: regression/cases/syslog_splunk_hec_logs/data {#regression-cases-syslog_splunk_hec_logs-data}

# Documentation: data

**Path**: `regression/cases/syslog_splunk_hec_logs/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.026238*


---



# Chapter: regression/cases/syslog_splunk_hec_logs {#regression-cases-syslog_splunk_hec_logs}

# Documentation: syslog_splunk_hec_logs

**Path**: `regression/cases/syslog_splunk_hec_logs`

## Purpose

Directory containing files related to syslog_splunk_hec_logs

## Contents Overview


---
*Generated on 2025-11-19T02:19:56.022737*


---



# Chapter: regression {#regression}

# Documentation: regression

**Path**: `regression`

## Purpose

Regression test cases

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:55.785695*


---



# Chapter: rfcs/2020-04-04-2221-kubernetes-integration {#rfcs-2020-04-04-2221-kubernetes-integration}

# Documentation: 2020-04-04-2221-kubernetes-integration

**Path**: `rfcs/2020-04-04-2221-kubernetes-integration`

## Purpose

Directory containing files related to 2020-04-04-2221-kubernetes-integration

## Contents Overview

File types in this directory:
- `.pu`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.101216*


---



# Chapter: rfcs {#rfcs}

# Documentation: rfcs

**Path**: `rfcs`

## Purpose

Directory containing files related to rfcs

## Contents Overview

File types in this directory:
- `.md`: 74 file(s)

---
*Generated on 2025-11-19T02:19:56.066478*


---



# Chapter: rust-doc {#rust-doc}

# Documentation: rust-doc

**Path**: `rust-doc`

## Purpose

Directory containing files related to rust-doc

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.104085*


---



# Chapter: scripts/cross {#scripts-cross}

# Documentation: cross

**Path**: `scripts/cross`

## Purpose

Directory containing files related to cross

## Contents Overview

File types in this directory:
- `.sh`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.145071*


---



# Chapter: scripts {#scripts}

# Documentation: scripts

**Path**: `scripts`

## Purpose

Utility scripts

## Contents Overview

File types in this directory:
- `.awk`: 1 file(s)
- `.lock`: 1 file(s)
- `.md`: 1 file(s)
- `.rb`: 3 file(s)
- `.sh`: 29 file(s)
- `no-ext`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.127985*


---



# Chapter: scripts/environment {#scripts-environment}

# Documentation: environment

**Path**: `scripts/environment`

## Purpose

Directory containing files related to environment

## Contents Overview

File types in this directory:
- `.ps1`: 1 file(s)
- `.sh`: 8 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.152825*


---



# Chapter: scripts/util {#scripts-util}

# Documentation: util

**Path**: `scripts/util`

## Purpose

Directory containing files related to util

## Contents Overview

File types in this directory:
- `.rb`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.161087*


---



# Chapter: specs {#specs}

# Documentation: specs

**Path**: `specs`

## Purpose

Directory containing files related to specs

## Contents Overview


---
*Generated on 2025-11-19T02:19:56.166437*


---



# Chapter: src/api {#src-api}

# Documentation: api

**Path**: `src/api`

## Purpose

Directory containing files related to api

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.299862*


---



# Chapter: src/api/schema/components {#src-api-schema-components}

# Documentation: components

**Path**: `src/api/schema/components`

## Purpose

Directory containing files related to components

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:56.319330*


---



# Chapter: src/api/schema {#src-api-schema}

# Documentation: schema

**Path**: `src/api/schema`

## Purpose

Directory containing files related to schema

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:56.311285*


---



# Chapter: src/api/schema/events {#src-api-schema-events}

# Documentation: events

**Path**: `src/api/schema/events`

## Purpose

Directory containing files related to events

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.328481*


---



# Chapter: src/api/schema/metrics {#src-api-schema-metrics}

# Documentation: metrics

**Path**: `src/api/schema/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 11 file(s)

---
*Generated on 2025-11-19T02:19:56.342671*


---



# Chapter: src/api/schema/metrics/sink {#src-api-schema-metrics-sink}

# Documentation: sink

**Path**: `src/api/schema/metrics/sink`

## Purpose

Directory containing files related to sink

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:56.351853*


---



# Chapter: src/api/schema/metrics/source {#src-api-schema-metrics-source}

# Documentation: source

**Path**: `src/api/schema/metrics/source`

## Purpose

Directory containing files related to source

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.358323*


---



# Chapter: src/api/schema/metrics/transform {#src-api-schema-metrics-transform}

# Documentation: transform

**Path**: `src/api/schema/metrics/transform`

## Purpose

Directory containing files related to transform

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:56.363758*


---



# Chapter: src/aws {#src-aws}

# Documentation: aws

**Path**: `src/aws`

## Purpose

Directory containing files related to aws

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.368936*


---



# Chapter: src/codecs/decoding {#src-codecs-decoding}

# Documentation: decoding

**Path**: `src/codecs/decoding`

## Purpose

Directory containing files related to decoding

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.380105*


---



# Chapter: src/codecs {#src-codecs}

# Documentation: codecs

**Path**: `src/codecs`

## Purpose

Directory containing files related to codecs

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:56.375066*


---



# Chapter: src/codecs/encoding {#src-codecs-encoding}

# Documentation: encoding

**Path**: `src/codecs/encoding`

## Purpose

Directory containing files related to encoding

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.385899*


---



# Chapter: src/common {#src-common}

# Documentation: common

**Path**: `src/common`

## Purpose

Directory containing files related to common

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:56.394044*


---



# Chapter: src/common/http {#src-common-http}

# Documentation: http

**Path**: `src/common/http`

## Purpose

Directory containing files related to http

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.399906*


---



# Chapter: src/components {#src-components}

# Documentation: components

**Path**: `src/components`

## Purpose

Directory containing files related to components

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.406321*


---



# Chapter: src/components/validation {#src-components-validation}

# Documentation: validation

**Path**: `src/components/validation`

## Purpose

Directory containing files related to validation

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.412874*


---



# Chapter: src/components/validation/resources {#src-components-validation-resources}

# Documentation: resources

**Path**: `src/components/validation/resources`

## Purpose

Directory containing files related to resources

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.420423*


---



# Chapter: src/components/validation/runner {#src-components-validation-runner}

# Documentation: runner

**Path**: `src/components/validation/runner`

## Purpose

Directory containing files related to runner

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.428135*


---



# Chapter: src/components/validation/validators/component_spec {#src-components-validation-validators-component_spec}

# Documentation: component_spec

**Path**: `src/components/validation/validators/component_spec`

## Purpose

Directory containing files related to component_spec

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.438426*


---



# Chapter: src/components/validation/validators {#src-components-validation-validators}

# Documentation: validators

**Path**: `src/components/validation/validators`

## Purpose

Directory containing files related to validators

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.434632*


---



# Chapter: src/conditions {#src-conditions}

# Documentation: conditions

**Path**: `src/conditions`

## Purpose

Directory containing files related to conditions

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.443946*


---



# Chapter: src/config {#src-config}

# Documentation: config

**Path**: `src/config`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.rs`: 19 file(s)

---
*Generated on 2025-11-19T02:19:56.459750*


---



# Chapter: src/config/loading {#src-config-loading}

# Documentation: loading

**Path**: `src/config/loading`

## Purpose

Directory containing files related to loading

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.474368*


---



# Chapter: src/config/unit_test {#src-config-unit_test}

# Documentation: unit_test

**Path**: `src/config/unit_test`

## Purpose

Directory containing files related to unit_test

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.482352*


---



# Chapter: src {#src}

# Documentation: src

**Path**: `src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 35 file(s)

---
*Generated on 2025-11-19T02:19:56.274566*


---



# Chapter: src/enrichment_tables {#src-enrichment_tables}

# Documentation: enrichment_tables

**Path**: `src/enrichment_tables`

## Purpose

Directory containing files related to enrichment_tables

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.489144*


---



# Chapter: src/enrichment_tables/memory {#src-enrichment_tables-memory}

# Documentation: memory

**Path**: `src/enrichment_tables/memory`

## Purpose

Directory containing files related to memory

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:56.496016*


---



# Chapter: src/internal_events {#src-internal_events}

# Documentation: internal_events

**Path**: `src/internal_events`

## Purpose

Directory containing files related to internal_events

## Contents Overview

File types in this directory:
- `.rs`: 77 file(s)

---
*Generated on 2025-11-19T02:19:56.541656*


---



# Chapter: src/internal_telemetry/allocations/allocator {#src-internal_telemetry-allocations-allocator}

# Documentation: allocator

**Path**: `src/internal_telemetry/allocations/allocator`

## Purpose

Directory containing files related to allocator

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.581705*


---



# Chapter: src/internal_telemetry/allocations {#src-internal_telemetry-allocations}

# Documentation: allocations

**Path**: `src/internal_telemetry/allocations`

## Purpose

Directory containing files related to allocations

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.574013*


---



# Chapter: src/internal_telemetry {#src-internal_telemetry}

# Documentation: internal_telemetry

**Path**: `src/internal_telemetry`

## Purpose

Directory containing files related to internal_telemetry

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.570223*


---



# Chapter: src/kubernetes {#src-kubernetes}

# Documentation: kubernetes

**Path**: `src/kubernetes`

## Purpose

Directory containing files related to kubernetes

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.588065*


---



# Chapter: src/proto {#src-proto}

# Documentation: proto

**Path**: `src/proto`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:56.591832*


---



# Chapter: src/providers {#src-providers}

# Documentation: providers

**Path**: `src/providers`

## Purpose

Directory containing files related to providers

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:56.595647*


---



# Chapter: src/secrets {#src-secrets}

# Documentation: secrets

**Path**: `src/secrets`

## Purpose

Directory containing files related to secrets

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.602002*


---



# Chapter: src/sinks/amqp {#src-sinks-amqp}

# Documentation: amqp

**Path**: `src/sinks/amqp`

## Purpose

Directory containing files related to amqp

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:56.663591*


---



# Chapter: src/sinks/appsignal {#src-sinks-appsignal}

# Documentation: appsignal

**Path**: `src/sinks/appsignal`

## Purpose

Directory containing files related to appsignal

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:56.674543*


---



# Chapter: src/sinks/aws_cloudwatch_logs {#src-sinks-aws_cloudwatch_logs}

# Documentation: aws_cloudwatch_logs

**Path**: `src/sinks/aws_cloudwatch_logs`

## Purpose

Directory containing files related to aws_cloudwatch_logs

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:56.685424*


---



# Chapter: src/sinks/aws_cloudwatch_metrics {#src-sinks-aws_cloudwatch_metrics}

# Documentation: aws_cloudwatch_metrics

**Path**: `src/sinks/aws_cloudwatch_metrics`

## Purpose

Directory containing files related to aws_cloudwatch_metrics

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.694039*


---



# Chapter: src/sinks/aws_kinesis {#src-sinks-aws_kinesis}

# Documentation: aws_kinesis

**Path**: `src/sinks/aws_kinesis`

## Purpose

Directory containing files related to aws_kinesis

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.703161*


---



# Chapter: src/sinks/aws_kinesis/firehose {#src-sinks-aws_kinesis-firehose}

# Documentation: firehose

**Path**: `src/sinks/aws_kinesis/firehose`

## Purpose

Directory containing files related to firehose

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:56.711358*


---



# Chapter: src/sinks/aws_kinesis/streams {#src-sinks-aws_kinesis-streams}

# Documentation: streams

**Path**: `src/sinks/aws_kinesis/streams`

## Purpose

Directory containing files related to streams

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.718328*


---



# Chapter: src/sinks/aws_s3 {#src-sinks-aws_s3}

# Documentation: aws_s3

**Path**: `src/sinks/aws_s3`

## Purpose

Directory containing files related to aws_s3

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.725331*


---



# Chapter: src/sinks/aws_s_s {#src-sinks-aws_s_s}

# Documentation: aws_s_s

**Path**: `src/sinks/aws_s_s`

## Purpose

Directory containing files related to aws_s_s

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:56.737032*


---



# Chapter: src/sinks/aws_s_s/sns {#src-sinks-aws_s_s-sns}

# Documentation: sns

**Path**: `src/sinks/aws_s_s/sns`

## Purpose

Directory containing files related to sns

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.747182*


---



# Chapter: src/sinks/aws_s_s/sqs {#src-sinks-aws_s_s-sqs}

# Documentation: sqs

**Path**: `src/sinks/aws_s_s/sqs`

## Purpose

Directory containing files related to sqs

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.754153*


---



# Chapter: src/sinks/axiom {#src-sinks-axiom}

# Documentation: axiom

**Path**: `src/sinks/axiom`

## Purpose

Directory containing files related to axiom

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.759555*


---



# Chapter: src/sinks/azure_blob {#src-sinks-azure_blob}

# Documentation: azure_blob

**Path**: `src/sinks/azure_blob`

## Purpose

Directory containing files related to azure_blob

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:56.767202*


---



# Chapter: src/sinks/azure_common {#src-sinks-azure_common}

# Documentation: azure_common

**Path**: `src/sinks/azure_common`

## Purpose

Directory containing files related to azure_common

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.773548*


---



# Chapter: src/sinks/azure_monitor_logs {#src-sinks-azure_monitor_logs}

# Documentation: azure_monitor_logs

**Path**: `src/sinks/azure_monitor_logs`

## Purpose

Directory containing files related to azure_monitor_logs

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:56.781805*


---



# Chapter: src/sinks/blackhole {#src-sinks-blackhole}

# Documentation: blackhole

**Path**: `src/sinks/blackhole`

## Purpose

Directory containing files related to blackhole

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.787902*


---



# Chapter: src/sinks/clickhouse {#src-sinks-clickhouse}

# Documentation: clickhouse

**Path**: `src/sinks/clickhouse`

## Purpose

Directory containing files related to clickhouse

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.794540*


---



# Chapter: src/sinks/console {#src-sinks-console}

# Documentation: console

**Path**: `src/sinks/console`

## Purpose

Directory containing files related to console

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.801143*


---



# Chapter: src/sinks/databend {#src-sinks-databend}

# Documentation: databend

**Path**: `src/sinks/databend`

## Purpose

Directory containing files related to databend

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:56.809875*


---



# Chapter: src/sinks/datadog {#src-sinks-datadog}

# Documentation: datadog

**Path**: `src/sinks/datadog`

## Purpose

Directory containing files related to datadog

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:56.823832*


---



# Chapter: src/sinks/datadog/events {#src-sinks-datadog-events}

# Documentation: events

**Path**: `src/sinks/datadog/events`

## Purpose

Directory containing files related to events

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.831194*


---



# Chapter: src/sinks/datadog/logs {#src-sinks-datadog-logs}

# Documentation: logs

**Path**: `src/sinks/datadog/logs`

## Purpose

Directory containing files related to logs

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.840054*


---



# Chapter: src/sinks/datadog/metrics {#src-sinks-datadog-metrics}

# Documentation: metrics

**Path**: `src/sinks/datadog/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:56.851929*


---



# Chapter: src/sinks/datadog/traces/apm_stats {#src-sinks-datadog-traces-apm_stats}

# Documentation: apm_stats

**Path**: `src/sinks/datadog/traces/apm_stats`

## Purpose

Directory containing files related to apm_stats

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.876083*


---



# Chapter: src/sinks/datadog/traces {#src-sinks-datadog-traces}

# Documentation: traces

**Path**: `src/sinks/datadog/traces`

## Purpose

Directory containing files related to traces

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:56.865038*


---



# Chapter: src/sinks {#src-sinks}

# Documentation: sinks

**Path**: `src/sinks`

## Purpose

Directory containing files related to sinks

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:56.654507*


---



# Chapter: src/sinks/elasticsearch {#src-sinks-elasticsearch}

# Documentation: elasticsearch

**Path**: `src/sinks/elasticsearch`

## Purpose

Directory containing files related to elasticsearch

## Contents Overview

File types in this directory:
- `.rs`: 11 file(s)

---
*Generated on 2025-11-19T02:19:56.888081*


---



# Chapter: src/sinks/file {#src-sinks-file}

# Documentation: file

**Path**: `src/sinks/file`

## Purpose

Directory containing files related to file

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:56.897151*


---



# Chapter: src/sinks/gcp {#src-sinks-gcp}

# Documentation: gcp

**Path**: `src/sinks/gcp`

## Purpose

Directory containing files related to gcp

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.904912*


---



# Chapter: src/sinks/gcp/stackdriver {#src-sinks-gcp-stackdriver}

# Documentation: stackdriver

**Path**: `src/sinks/gcp/stackdriver`

## Purpose

Directory containing files related to stackdriver

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.911399*


---



# Chapter: src/sinks/gcp/stackdriver/logs {#src-sinks-gcp-stackdriver-logs}

# Documentation: logs

**Path**: `src/sinks/gcp/stackdriver/logs`

## Purpose

Directory containing files related to logs

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:56.918760*


---



# Chapter: src/sinks/gcp/stackdriver/metrics {#src-sinks-gcp-stackdriver-metrics}

# Documentation: metrics

**Path**: `src/sinks/gcp/stackdriver/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:56.928656*


---



# Chapter: src/sinks/gcp_chronicle {#src-sinks-gcp_chronicle}

# Documentation: gcp_chronicle

**Path**: `src/sinks/gcp_chronicle`

## Purpose

Directory containing files related to gcp_chronicle

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:56.935195*


---



# Chapter: src/sinks/gcs_common {#src-sinks-gcs_common}

# Documentation: gcs_common

**Path**: `src/sinks/gcs_common`

## Purpose

Directory containing files related to gcs_common

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:56.942556*


---



# Chapter: src/sinks/greptimedb {#src-sinks-greptimedb}

# Documentation: greptimedb

**Path**: `src/sinks/greptimedb`

## Purpose

Directory containing files related to greptimedb

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:56.948579*


---



# Chapter: src/sinks/greptimedb/logs {#src-sinks-greptimedb-logs}

# Documentation: logs

**Path**: `src/sinks/greptimedb/logs`

## Purpose

Directory containing files related to logs

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:56.955347*


---



# Chapter: src/sinks/greptimedb/metrics {#src-sinks-greptimedb-metrics}

# Documentation: metrics

**Path**: `src/sinks/greptimedb/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:56.964049*


---



# Chapter: src/sinks/honeycomb {#src-sinks-honeycomb}

# Documentation: honeycomb

**Path**: `src/sinks/honeycomb`

## Purpose

Directory containing files related to honeycomb

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:56.973316*


---



# Chapter: src/sinks/http {#src-sinks-http}

# Documentation: http

**Path**: `src/sinks/http`

## Purpose

Directory containing files related to http

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:56.981635*


---



# Chapter: src/sinks/humio {#src-sinks-humio}

# Documentation: humio

**Path**: `src/sinks/humio`

## Purpose

Directory containing files related to humio

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.988829*


---



# Chapter: src/sinks/influxdb {#src-sinks-influxdb}

# Documentation: influxdb

**Path**: `src/sinks/influxdb`

## Purpose

Directory containing files related to influxdb

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:56.994040*


---



# Chapter: src/sinks/kafka {#src-sinks-kafka}

# Documentation: kafka

**Path**: `src/sinks/kafka`

## Purpose

Directory containing files related to kafka

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:57.003176*


---



# Chapter: src/sinks/keep {#src-sinks-keep}

# Documentation: keep

**Path**: `src/sinks/keep`

## Purpose

Directory containing files related to keep

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:57.012157*


---



# Chapter: src/sinks/loki {#src-sinks-loki}

# Documentation: loki

**Path**: `src/sinks/loki`

## Purpose

Directory containing files related to loki

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:57.022188*


---



# Chapter: src/sinks/mqtt {#src-sinks-mqtt}

# Documentation: mqtt

**Path**: `src/sinks/mqtt`

## Purpose

Directory containing files related to mqtt

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:57.033903*


---



# Chapter: src/sinks/nats {#src-sinks-nats}

# Documentation: nats

**Path**: `src/sinks/nats`

## Purpose

Directory containing files related to nats

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:57.043058*


---



# Chapter: src/sinks/new_relic {#src-sinks-new_relic}

# Documentation: new_relic

**Path**: `src/sinks/new_relic`

## Purpose

Directory containing files related to new_relic

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:57.055886*


---



# Chapter: src/sinks/opentelemetry {#src-sinks-opentelemetry}

# Documentation: opentelemetry

**Path**: `src/sinks/opentelemetry`

## Purpose

Directory containing files related to opentelemetry

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.062395*


---



# Chapter: src/sinks/postgres {#src-sinks-postgres}

# Documentation: postgres

**Path**: `src/sinks/postgres`

## Purpose

Directory containing files related to postgres

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:57.067610*


---



# Chapter: src/sinks/prometheus {#src-sinks-prometheus}

# Documentation: prometheus

**Path**: `src/sinks/prometheus`

## Purpose

Directory containing files related to prometheus

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.075381*


---



# Chapter: src/sinks/prometheus/remote_write {#src-sinks-prometheus-remote_write}

# Documentation: remote_write

**Path**: `src/sinks/prometheus/remote_write`

## Purpose

Directory containing files related to remote_write

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:57.084758*


---



# Chapter: src/sinks/pulsar {#src-sinks-pulsar}

# Documentation: pulsar

**Path**: `src/sinks/pulsar`

## Purpose

Directory containing files related to pulsar

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:57.094466*


---



# Chapter: src/sinks/redis {#src-sinks-redis}

# Documentation: redis

**Path**: `src/sinks/redis`

## Purpose

Directory containing files related to redis

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:57.105030*


---



# Chapter: src/sinks/s3_common {#src-sinks-s3_common}

# Documentation: s3_common

**Path**: `src/sinks/s3_common`

## Purpose

Directory containing files related to s3_common

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:57.113902*


---



# Chapter: src/sinks/sematext {#src-sinks-sematext}

# Documentation: sematext

**Path**: `src/sinks/sematext`

## Purpose

Directory containing files related to sematext

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.120398*


---



# Chapter: src/sinks/splunk_hec/common {#src-sinks-splunk_hec-common}

# Documentation: common

**Path**: `src/sinks/splunk_hec/common`

## Purpose

Directory containing files related to common

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:57.134645*


---



# Chapter: src/sinks/splunk_hec {#src-sinks-splunk_hec}

# Documentation: splunk_hec

**Path**: `src/sinks/splunk_hec`

## Purpose

Directory containing files related to splunk_hec

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.127780*


---



# Chapter: src/sinks/splunk_hec/logs {#src-sinks-splunk_hec-logs}

# Documentation: logs

**Path**: `src/sinks/splunk_hec/logs`

## Purpose

Directory containing files related to logs

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:57.144149*


---



# Chapter: src/sinks/splunk_hec/metrics {#src-sinks-splunk_hec-metrics}

# Documentation: metrics

**Path**: `src/sinks/splunk_hec/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:57.153367*


---



# Chapter: src/sinks/statsd {#src-sinks-statsd}

# Documentation: statsd

**Path**: `src/sinks/statsd`

## Purpose

Directory containing files related to statsd

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:57.163070*


---



# Chapter: src/sinks/util/adaptive_concurrency {#src-sinks-util-adaptive_concurrency}

# Documentation: adaptive_concurrency

**Path**: `src/sinks/util/adaptive_concurrency`

## Purpose

Directory containing files related to adaptive_concurrency

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:57.205387*


---



# Chapter: src/sinks/util/buffer {#src-sinks-util-buffer}

# Documentation: buffer

**Path**: `src/sinks/util/buffer`

## Purpose

Directory containing files related to buffer

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:57.214655*


---



# Chapter: src/sinks/util/buffer/metrics {#src-sinks-util-buffer-metrics}

# Documentation: metrics

**Path**: `src/sinks/util/buffer/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.221077*


---



# Chapter: src/sinks/util {#src-sinks-util}

# Documentation: util

**Path**: `src/sinks/util`

## Purpose

Directory containing files related to util

## Contents Overview

File types in this directory:
- `.rs`: 25 file(s)

---
*Generated on 2025-11-19T02:19:57.186596*


---



# Chapter: src/sinks/util/service {#src-sinks-util-service}

# Documentation: service

**Path**: `src/sinks/util/service`

## Purpose

Directory containing files related to service

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.227751*


---



# Chapter: src/sinks/util/service/net {#src-sinks-util-service-net}

# Documentation: net

**Path**: `src/sinks/util/service/net`

## Purpose

Directory containing files related to net

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.234590*


---



# Chapter: src/sinks/vector {#src-sinks-vector}

# Documentation: vector

**Path**: `src/sinks/vector`

## Purpose

Directory containing files related to vector

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.240298*


---



# Chapter: src/sinks/webhdfs {#src-sinks-webhdfs}

# Documentation: webhdfs

**Path**: `src/sinks/webhdfs`

## Purpose

Directory containing files related to webhdfs

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.246093*


---



# Chapter: src/sinks/websocket {#src-sinks-websocket}

# Documentation: websocket

**Path**: `src/sinks/websocket`

## Purpose

Directory containing files related to websocket

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.251823*


---



# Chapter: src/sinks/websocket_server {#src-sinks-websocket_server}

# Documentation: websocket_server

**Path**: `src/sinks/websocket_server`

## Purpose

Directory containing files related to websocket_server

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.257961*


---



# Chapter: src/sources/apache_metrics {#src-sources-apache_metrics}

# Documentation: apache_metrics

**Path**: `src/sources/apache_metrics`

## Purpose

Directory containing files related to apache_metrics

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.306034*


---



# Chapter: src/sources/aws_ecs_metrics {#src-sources-aws_ecs_metrics}

# Documentation: aws_ecs_metrics

**Path**: `src/sources/aws_ecs_metrics`

## Purpose

Directory containing files related to aws_ecs_metrics

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.310473*


---



# Chapter: src/sources/aws_kinesis_firehose {#src-sources-aws_kinesis_firehose}

# Documentation: aws_kinesis_firehose

**Path**: `src/sources/aws_kinesis_firehose`

## Purpose

Directory containing files related to aws_kinesis_firehose

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:57.315986*


---



# Chapter: src/sources/aws_s3 {#src-sources-aws_s3}

# Documentation: aws_s3

**Path**: `src/sources/aws_s3`

## Purpose

Directory containing files related to aws_s3

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.322653*


---



# Chapter: src/sources/aws_sqs {#src-sources-aws_sqs}

# Documentation: aws_sqs

**Path**: `src/sources/aws_sqs`

## Purpose

Directory containing files related to aws_sqs

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.328282*


---



# Chapter: src/sources/datadog_agent {#src-sources-datadog_agent}

# Documentation: datadog_agent

**Path**: `src/sources/datadog_agent`

## Purpose

Directory containing files related to datadog_agent

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:57.335592*


---



# Chapter: src/sources/dnstap {#src-sources-dnstap}

# Documentation: dnstap

**Path**: `src/sources/dnstap`

## Purpose

Directory containing files related to dnstap

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.343487*


---



# Chapter: src/sources {#src-sources}

# Documentation: sources

**Path**: `src/sources`

## Purpose

Directory containing files related to sources

## Contents Overview

File types in this directory:
- `.rs`: 16 file(s)

---
*Generated on 2025-11-19T02:19:57.292954*


---



# Chapter: src/sources/docker_logs {#src-sources-docker_logs}

# Documentation: docker_logs

**Path**: `src/sources/docker_logs`

## Purpose

Directory containing files related to docker_logs

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.348545*


---



# Chapter: src/sources/eventstoredb_metrics {#src-sources-eventstoredb_metrics}

# Documentation: eventstoredb_metrics

**Path**: `src/sources/eventstoredb_metrics`

## Purpose

Directory containing files related to eventstoredb_metrics

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.353155*


---



# Chapter: src/sources/exec {#src-sources-exec}

# Documentation: exec

**Path**: `src/sources/exec`

## Purpose

Directory containing files related to exec

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.357893*


---



# Chapter: src/sources/file_descriptors {#src-sources-file_descriptors}

# Documentation: file_descriptors

**Path**: `src/sources/file_descriptors`

## Purpose

Directory containing files related to file_descriptors

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.363094*


---



# Chapter: src/sources/fluent {#src-sources-fluent}

# Documentation: fluent

**Path**: `src/sources/fluent`

## Purpose

Directory containing files related to fluent

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.369023*


---



# Chapter: src/sources/host_metrics {#src-sources-host_metrics}

# Documentation: host_metrics

**Path**: `src/sources/host_metrics`

## Purpose

Directory containing files related to host_metrics

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:57.377446*


---



# Chapter: src/sources/http_client {#src-sources-http_client}

# Documentation: http_client

**Path**: `src/sources/http_client`

## Purpose

Directory containing files related to http_client

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.385823*


---



# Chapter: src/sources/kubernetes_logs {#src-sources-kubernetes_logs}

# Documentation: kubernetes_logs

**Path**: `src/sources/kubernetes_logs`

## Purpose

Directory containing files related to kubernetes_logs

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:57.397154*


---



# Chapter: src/sources/kubernetes_logs/parser {#src-sources-kubernetes_logs-parser}

# Documentation: parser

**Path**: `src/sources/kubernetes_logs/parser`

## Purpose

Directory containing files related to parser

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.405672*


---



# Chapter: src/sources/kubernetes_logs/transform_utils {#src-sources-kubernetes_logs-transform_utils}

# Documentation: transform_utils

**Path**: `src/sources/kubernetes_logs/transform_utils`

## Purpose

Directory containing files related to transform_utils

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.410533*


---



# Chapter: src/sources/mongodb_metrics {#src-sources-mongodb_metrics}

# Documentation: mongodb_metrics

**Path**: `src/sources/mongodb_metrics`

## Purpose

Directory containing files related to mongodb_metrics

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.414980*


---



# Chapter: src/sources/mqtt {#src-sources-mqtt}

# Documentation: mqtt

**Path**: `src/sources/mqtt`

## Purpose

Directory containing files related to mqtt

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.420344*


---



# Chapter: src/sources/nats {#src-sources-nats}

# Documentation: nats

**Path**: `src/sources/nats`

## Purpose

Directory containing files related to nats

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.425803*


---



# Chapter: src/sources/nginx_metrics {#src-sources-nginx_metrics}

# Documentation: nginx_metrics

**Path**: `src/sources/nginx_metrics`

## Purpose

Directory containing files related to nginx_metrics

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.430825*


---



# Chapter: src/sources/okta {#src-sources-okta}

# Documentation: okta

**Path**: `src/sources/okta`

## Purpose

Directory containing files related to okta

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.436454*


---



# Chapter: src/sources/opentelemetry {#src-sources-opentelemetry}

# Documentation: opentelemetry

**Path**: `src/sources/opentelemetry`

## Purpose

Directory containing files related to opentelemetry

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:57.443954*


---



# Chapter: src/sources/prometheus {#src-sources-prometheus}

# Documentation: prometheus

**Path**: `src/sources/prometheus`

## Purpose

Directory containing files related to prometheus

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:57.451647*


---



# Chapter: src/sources/redis {#src-sources-redis}

# Documentation: redis

**Path**: `src/sources/redis`

## Purpose

Directory containing files related to redis

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.458744*


---



# Chapter: src/sources/socket {#src-sources-socket}

# Documentation: socket

**Path**: `src/sources/socket`

## Purpose

Directory containing files related to socket

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.464437*


---



# Chapter: src/sources/splunk_hec {#src-sources-splunk_hec}

# Documentation: splunk_hec

**Path**: `src/sources/splunk_hec`

## Purpose

Directory containing files related to splunk_hec

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.470308*


---



# Chapter: src/sources/statsd {#src-sources-statsd}

# Documentation: statsd

**Path**: `src/sources/statsd`

## Purpose

Directory containing files related to statsd

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.476144*


---



# Chapter: src/sources/util {#src-sources-util}

# Documentation: util

**Path**: `src/sources/util`

## Purpose

Directory containing files related to util

## Contents Overview

File types in this directory:
- `.rs`: 11 file(s)

---
*Generated on 2025-11-19T02:19:57.488654*


---



# Chapter: src/sources/util/grpc {#src-sources-util-grpc}

# Documentation: grpc

**Path**: `src/sources/util/grpc`

## Purpose

Directory containing files related to grpc

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.496934*


---



# Chapter: src/sources/util/http {#src-sources-util-http}

# Documentation: http

**Path**: `src/sources/util/http`

## Purpose

Directory containing files related to http

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:57.503716*


---



# Chapter: src/sources/util/net {#src-sources-util-net}

# Documentation: net

**Path**: `src/sources/util/net`

## Purpose

Directory containing files related to net

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.511180*


---



# Chapter: src/sources/util/net/tcp {#src-sources-util-net-tcp}

# Documentation: tcp

**Path**: `src/sources/util/net/tcp`

## Purpose

Directory containing files related to tcp

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.515902*


---



# Chapter: src/sources/vector {#src-sources-vector}

# Documentation: vector

**Path**: `src/sources/vector`

## Purpose

Directory containing files related to vector

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.520190*


---



# Chapter: src/sources/websocket {#src-sources-websocket}

# Documentation: websocket

**Path**: `src/sources/websocket`

## Purpose

Directory containing files related to websocket

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.524495*


---



# Chapter: src/tap {#src-tap}

# Documentation: tap

**Path**: `src/tap`

## Purpose

Directory containing files related to tap

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.529190*


---



# Chapter: src/test_util {#src-test_util}

# Documentation: test_util

**Path**: `src/test_util`

## Purpose

Directory containing files related to test_util

## Contents Overview

File types in this directory:
- `.rs`: 8 file(s)

---
*Generated on 2025-11-19T02:19:57.538715*


---



# Chapter: src/test_util/mock {#src-test_util-mock}

# Documentation: mock

**Path**: `src/test_util/mock`

## Purpose

Directory containing files related to mock

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.547742*


---



# Chapter: src/test_util/mock/sinks {#src-test_util-mock-sinks}

# Documentation: sinks

**Path**: `src/test_util/mock/sinks`

## Purpose

Directory containing files related to sinks

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:57.554589*


---



# Chapter: src/test_util/mock/sources {#src-test_util-mock-sources}

# Documentation: sources

**Path**: `src/test_util/mock/sources`

## Purpose

Directory containing files related to sources

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:57.562959*


---



# Chapter: src/test_util/mock/transforms {#src-test_util-mock-transforms}

# Documentation: transforms

**Path**: `src/test_util/mock/transforms`

## Purpose

Directory containing files related to transforms

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.569239*


---



# Chapter: src/top {#src-top}

# Documentation: top

**Path**: `src/top`

## Purpose

Directory containing files related to top

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.573652*


---



# Chapter: src/topology {#src-topology}

# Documentation: topology

**Path**: `src/topology`

## Purpose

Directory containing files related to topology

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:57.581036*


---



# Chapter: src/topology/test {#src-topology-test}

# Documentation: test

**Path**: `src/topology/test`

## Purpose

Directory containing files related to test

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:57.591955*


---



# Chapter: src/transforms/dedupe {#src-transforms-dedupe}

# Documentation: dedupe

**Path**: `src/transforms/dedupe`

## Purpose

Directory containing files related to dedupe

## Contents Overview

File types in this directory:
- `.rs`: 5 file(s)

---
*Generated on 2025-11-19T02:19:57.616979*


---



# Chapter: src/transforms {#src-transforms}

# Documentation: transforms

**Path**: `src/transforms`

## Purpose

Directory containing files related to transforms

## Contents Overview

File types in this directory:
- `.rs`: 10 file(s)

---
*Generated on 2025-11-19T02:19:57.607989*


---



# Chapter: src/transforms/exclusive_route {#src-transforms-exclusive_route}

# Documentation: exclusive_route

**Path**: `src/transforms/exclusive_route`

## Purpose

Directory containing files related to exclusive_route

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.623799*


---



# Chapter: src/transforms/lua {#src-transforms-lua}

# Documentation: lua

**Path**: `src/transforms/lua`

## Purpose

Directory containing files related to lua

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.629338*


---



# Chapter: src/transforms/lua/v1 {#src-transforms-lua-v1}

# Documentation: v1

**Path**: `src/transforms/lua/v1`

## Purpose

Directory containing files related to v1

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.632647*


---



# Chapter: src/transforms/lua/v2 {#src-transforms-lua-v2}

# Documentation: v2

**Path**: `src/transforms/lua/v2`

## Purpose

Directory containing files related to v2

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.636171*


---



# Chapter: src/transforms/reduce {#src-transforms-reduce}

# Documentation: reduce

**Path**: `src/transforms/reduce`

## Purpose

Directory containing files related to reduce

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.641633*


---



# Chapter: src/transforms/sample {#src-transforms-sample}

# Documentation: sample

**Path**: `src/transforms/sample`

## Purpose

Directory containing files related to sample

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.647560*


---



# Chapter: src/transforms/tag_cardinality_limit {#src-transforms-tag_cardinality_limit}

# Documentation: tag_cardinality_limit

**Path**: `src/transforms/tag_cardinality_limit`

## Purpose

Directory containing files related to tag_cardinality_limit

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.654446*


---



# Chapter: src/transforms/throttle {#src-transforms-throttle}

# Documentation: throttle

**Path**: `src/transforms/throttle`

## Purpose

Directory containing files related to throttle

## Contents Overview

File types in this directory:
- `.rs`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.660456*


---



# Chapter: src/transforms/window {#src-transforms-window}

# Documentation: window

**Path**: `src/transforms/window`

## Purpose

Directory containing files related to window

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.666379*


---



# Chapter: testing {#testing}

# Documentation: testing

**Path**: `testing`

## Purpose

Directory containing files related to testing

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.674650*


---



# Chapter: testing/github-10430 {#testing-github-10430}

# Documentation: github-10430

**Path**: `testing/github-10430`

## Purpose

Directory containing files related to github-10430

## Contents Overview

File types in this directory:
- `.md`: 2 file(s)
- `.sh`: 1 file(s)
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.679803*


---



# Chapter: testing/github-10895 {#testing-github-10895}

# Documentation: github-10895

**Path**: `testing/github-10895`

## Purpose

Directory containing files related to github-10895

## Contents Overview

File types in this directory:
- `.md`: 2 file(s)
- `.sh`: 2 file(s)
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.685929*


---



# Chapter: testing/github-11039 {#testing-github-11039}

# Documentation: github-11039

**Path**: `testing/github-11039`

## Purpose

Directory containing files related to github-11039

## Contents Overview

File types in this directory:
- `.md`: 2 file(s)
- `.sh`: 2 file(s)
- `.toml`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.694371*


---



# Chapter: testing/github-11072 {#testing-github-11072}

# Documentation: github-11072

**Path**: `testing/github-11072`

## Purpose

Directory containing files related to github-11072

## Contents Overview

File types in this directory:
- `.md`: 2 file(s)
- `.sh`: 2 file(s)
- `.toml`: 2 file(s)
- `no-ext`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.702742*


---



# Chapter: testing/github-12069 {#testing-github-12069}

# Documentation: github-12069

**Path**: `testing/github-12069`

## Purpose

Directory containing files related to github-12069

## Contents Overview

File types in this directory:
- `.md`: 2 file(s)
- `.sh`: 2 file(s)
- `.toml`: 4 file(s)
- `no-ext`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.713389*


---



# Chapter: testing/github-20228 {#testing-github-20228}

# Documentation: github-20228

**Path**: `testing/github-20228`

## Purpose

Directory containing files related to github-20228

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.719179*


---



# Chapter: tests/behavior/config {#tests-behavior-config}

# Documentation: config

**Path**: `tests/behavior/config`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.802257*


---



# Chapter: tests/behavior {#tests-behavior}

# Documentation: behavior

**Path**: `tests/behavior`

## Purpose

Directory containing files related to behavior

## Contents Overview


---
*Generated on 2025-11-19T02:19:57.799403*


---



# Chapter: tests/behavior/formats {#tests-behavior-formats}

# Documentation: formats

**Path**: `tests/behavior/formats`

## Purpose

Directory containing files related to formats

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.805996*


---



# Chapter: tests/behavior/secrets {#tests-behavior-secrets}

# Documentation: secrets

**Path**: `tests/behavior/secrets`

## Purpose

Directory containing files related to secrets

## Contents Overview

File types in this directory:
- `.py`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.809960*


---



# Chapter: tests/behavior/transforms {#tests-behavior-transforms}

# Documentation: transforms

**Path**: `tests/behavior/transforms`

## Purpose

Directory containing files related to transforms

## Contents Overview

File types in this directory:
- `.toml`: 10 file(s)

---
*Generated on 2025-11-19T02:19:57.819104*


---



# Chapter: tests/config-dir {#tests-config-dir}

# Documentation: config-dir

**Path**: `tests/config-dir`

## Purpose

Configuration files

## Contents Overview


---
*Generated on 2025-11-19T02:19:57.826588*


---



# Chapter: tests/config-dir/globals {#tests-config-dir-globals}

# Documentation: globals

**Path**: `tests/config-dir/globals`

## Purpose

Directory containing files related to globals

## Contents Overview

File types in this directory:
- `.toml`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.829864*


---



# Chapter: tests/config-dir/globals-duplicate {#tests-config-dir-globals-duplicate}

# Documentation: globals-duplicate

**Path**: `tests/config-dir/globals-duplicate`

## Purpose

Directory containing files related to globals-duplicate

## Contents Overview

File types in this directory:
- `.toml`: 3 file(s)

---
*Generated on 2025-11-19T02:19:57.835461*


---



# Chapter: tests/config-dir/ignore-unknown {#tests-config-dir-ignore-unknown}

# Documentation: ignore-unknown

**Path**: `tests/config-dir/ignore-unknown`

## Purpose

Directory containing files related to ignore-unknown

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)
- `.txt`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.839423*


---



# Chapter: tests/data/adaptive-concurrency {#tests-data-adaptive-concurrency}

# Documentation: adaptive-concurrency

**Path**: `tests/data/adaptive-concurrency`

## Purpose

Directory containing files related to adaptive-concurrency

## Contents Overview

File types in this directory:
- `.toml`: 12 file(s)

---
*Generated on 2025-11-19T02:19:57.871537*


---



# Chapter: tests/data/ca/certs {#tests-data-ca-certs}

# Documentation: certs

**Path**: `tests/data/ca/certs`

## Purpose

Directory containing files related to certs

## Contents Overview

File types in this directory:
- `.pem`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.895105*


---



# Chapter: tests/data/ca {#tests-data-ca}

# Documentation: ca

**Path**: `tests/data/ca`

## Purpose

Directory containing files related to ca

## Contents Overview

File types in this directory:
- `.attr`: 1 file(s)
- `.cnf`: 1 file(s)
- `.old`: 3 file(s)
- `.txt`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.889641*


---



# Chapter: tests/data/ca/intermediate_client/certs {#tests-data-ca-intermediate_client-certs}

# Documentation: certs

**Path**: `tests/data/ca/intermediate_client/certs`

## Purpose

Directory containing files related to certs

## Contents Overview

File types in this directory:
- `.pem`: 4 file(s)

---
*Generated on 2025-11-19T02:19:57.913630*


---



# Chapter: tests/data/ca/intermediate_client/csr {#tests-data-ca-intermediate_client-csr}

# Documentation: csr

**Path**: `tests/data/ca/intermediate_client/csr`

## Purpose

Directory containing files related to csr

## Contents Overview

File types in this directory:
- `.pem`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.919331*


---



# Chapter: tests/data/ca/intermediate_client {#tests-data-ca-intermediate_client}

# Documentation: intermediate_client

**Path**: `tests/data/ca/intermediate_client`

## Purpose

Directory containing files related to intermediate_client

## Contents Overview

File types in this directory:
- `.attr`: 1 file(s)
- `.cnf`: 1 file(s)
- `.old`: 3 file(s)
- `.txt`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.904817*


---



# Chapter: tests/data/ca/intermediate_client/newcerts {#tests-data-ca-intermediate_client-newcerts}

# Documentation: newcerts

**Path**: `tests/data/ca/intermediate_client/newcerts`

## Purpose

Directory containing files related to newcerts

## Contents Overview

File types in this directory:
- `.pem`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.923228*


---



# Chapter: tests/data/ca/intermediate_client/private {#tests-data-ca-intermediate_client-private}

# Documentation: private

**Path**: `tests/data/ca/intermediate_client/private`

## Purpose

Directory containing files related to private

## Contents Overview

File types in this directory:
- `.pem`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.926981*


---



# Chapter: tests/data/ca/intermediate_server/certs {#tests-data-ca-intermediate_server-certs}

# Documentation: certs

**Path**: `tests/data/ca/intermediate_server/certs`

## Purpose

Directory containing files related to certs

## Contents Overview

File types in this directory:
- `.pem`: 18 file(s)

---
*Generated on 2025-11-19T02:19:57.957975*


---



# Chapter: tests/data/ca/intermediate_server/csr {#tests-data-ca-intermediate_server-csr}

# Documentation: csr

**Path**: `tests/data/ca/intermediate_server/csr`

## Purpose

Directory containing files related to csr

## Contents Overview

File types in this directory:
- `.pem`: 9 file(s)

---
*Generated on 2025-11-19T02:19:57.975455*


---



# Chapter: tests/data/ca/intermediate_server {#tests-data-ca-intermediate_server}

# Documentation: intermediate_server

**Path**: `tests/data/ca/intermediate_server`

## Purpose

Directory containing files related to intermediate_server

## Contents Overview

File types in this directory:
- `.attr`: 1 file(s)
- `.cnf`: 1 file(s)
- `.old`: 3 file(s)
- `.txt`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:57.940195*


---



# Chapter: tests/data/ca/intermediate_server/newcerts {#tests-data-ca-intermediate_server-newcerts}

# Documentation: newcerts

**Path**: `tests/data/ca/intermediate_server/newcerts`

## Purpose

Directory containing files related to newcerts

## Contents Overview

File types in this directory:
- `.pem`: 9 file(s)

---
*Generated on 2025-11-19T02:19:57.988047*


---



# Chapter: tests/data/ca/intermediate_server/private {#tests-data-ca-intermediate_server-private}

# Documentation: private

**Path**: `tests/data/ca/intermediate_server/private`

## Purpose

Directory containing files related to private

## Contents Overview

File types in this directory:
- `.pass`: 1 file(s)
- `.pem`: 9 file(s)

---
*Generated on 2025-11-19T02:19:57.999727*


---



# Chapter: tests/data/ca/newcerts {#tests-data-ca-newcerts}

# Documentation: newcerts

**Path**: `tests/data/ca/newcerts`

## Purpose

Directory containing files related to newcerts

## Contents Overview

File types in this directory:
- `.pem`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.006611*


---



# Chapter: tests/data/ca/private {#tests-data-ca-private}

# Documentation: private

**Path**: `tests/data/ca/private`

## Purpose

Directory containing files related to private

## Contents Overview

File types in this directory:
- `.pem`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.011110*


---



# Chapter: tests/data/cmd/config {#tests-data-cmd-config}

# Documentation: config

**Path**: `tests/data/cmd/config`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.017744*


---



# Chapter: tests/data/cmd {#tests-data-cmd}

# Documentation: cmd

**Path**: `tests/data/cmd`

## Purpose

Directory containing files related to cmd

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.014390*


---



# Chapter: tests/data {#tests-data}

# Documentation: data

**Path**: `tests/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.crt`: 1 file(s)
- `.csv`: 1 file(s)
- `.log`: 1 file(s)
- `.md`: 1 file(s)
- `.toml`: 1 file(s)
- `no-ext`: 2 file(s)

---
*Generated on 2025-11-19T02:19:57.857804*


---



# Chapter: tests/data/postgresql-local-socket {#tests-data-postgresql-local-socket}

# Documentation: postgresql-local-socket

**Path**: `tests/data/postgresql-local-socket`

## Purpose

Directory containing files related to postgresql-local-socket

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.021119*


---



# Chapter: tests/data/postgresql-local-socket-initdb {#tests-data-postgresql-local-socket-initdb}

# Documentation: postgresql-local-socket-initdb

**Path**: `tests/data/postgresql-local-socket-initdb`

## Purpose

Directory containing files related to postgresql-local-socket-initdb

## Contents Overview

File types in this directory:
- `.conf`: 1 file(s)
- `.sh`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.025313*


---



# Chapter: tests/data/protobuf {#tests-data-protobuf}

# Documentation: protobuf

**Path**: `tests/data/protobuf`

## Purpose

Protocol buffer definitions

## Contents Overview

File types in this directory:
- `.desc`: 1 file(s)
- `.md`: 1 file(s)
- `.pb`: 1 file(s)
- `.proto`: 1 file(s)
- `.py`: 1 file(s)
- `no-ext`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.032048*


---



# Chapter: tests/data/remap {#tests-data-remap}

# Documentation: remap

**Path**: `tests/data/remap`

## Purpose

Directory containing files related to remap

## Contents Overview

File types in this directory:
- `.vrl`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.037050*


---



# Chapter: tests/data/secret-backends/directory-secrets {#tests-data-secret-backends-directory-secrets}

# Documentation: directory-secrets

**Path**: `tests/data/secret-backends/directory-secrets`

## Purpose

Directory containing files related to directory-secrets

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.043191*


---



# Chapter: tests/data/secret-backends {#tests-data-secret-backends}

# Documentation: secret-backends

**Path**: `tests/data/secret-backends`

## Purpose

Directory containing files related to secret-backends

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.040233*


---



# Chapter: tests {#tests}

# Documentation: tests

**Path**: `tests`

## Purpose

Test files and test utilities

## Contents Overview


---
*Generated on 2025-11-19T02:19:57.793859*


---



# Chapter: tests/e2e/datadog {#tests-e2e-datadog}

# Documentation: datadog

**Path**: `tests/e2e/datadog`

## Purpose

Directory containing files related to datadog

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.063879*


---



# Chapter: tests/e2e/datadog/logs {#tests-e2e-datadog-logs}

# Documentation: logs

**Path**: `tests/e2e/datadog/logs`

## Purpose

Directory containing files related to logs

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.067175*


---



# Chapter: tests/e2e/datadog/metrics {#tests-e2e-datadog-metrics}

# Documentation: metrics

**Path**: `tests/e2e/datadog/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.072407*


---



# Chapter: tests/e2e/datadog-logs/data {#tests-e2e-datadog-logs-data}

# Documentation: data

**Path**: `tests/e2e/datadog-logs/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.083475*


---



# Chapter: tests/e2e/datadog-logs/data/logs.conf.d {#tests-e2e-datadog-logs-data-logs-conf-d}

# Documentation: logs.conf.d

**Path**: `tests/e2e/datadog-logs/data/logs.conf.d`

## Purpose

Directory containing files related to logs.conf.d

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.087031*


---



# Chapter: tests/e2e/datadog-logs {#tests-e2e-datadog-logs}

# Documentation: datadog-logs

**Path**: `tests/e2e/datadog-logs`

## Purpose

Directory containing files related to datadog-logs

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.079128*


---



# Chapter: tests/e2e/datadog-metrics/data {#tests-e2e-datadog-metrics-data}

# Documentation: data

**Path**: `tests/e2e/datadog-metrics/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.095192*


---



# Chapter: tests/e2e/datadog-metrics {#tests-e2e-datadog-metrics}

# Documentation: datadog-metrics

**Path**: `tests/e2e/datadog-metrics`

## Purpose

Directory containing files related to datadog-metrics

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.091924*


---



# Chapter: tests/e2e/datadog-metrics/dogstatsd_client {#tests-e2e-datadog-metrics-dogstatsd_client}

# Documentation: dogstatsd_client

**Path**: `tests/e2e/datadog-metrics/dogstatsd_client`

## Purpose

Directory containing files related to dogstatsd_client

## Contents Overview

File types in this directory:
- `.py`: 1 file(s)
- `.txt`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.099718*


---



# Chapter: tests/e2e {#tests-e2e}

# Documentation: e2e

**Path**: `tests/e2e`

## Purpose

Directory containing files related to e2e

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)
- `.rs`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.058031*


---



# Chapter: tests/e2e/opentelemetry {#tests-e2e-opentelemetry}

# Documentation: opentelemetry

**Path**: `tests/e2e/opentelemetry`

## Purpose

Directory containing files related to opentelemetry

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.104921*


---



# Chapter: tests/e2e/opentelemetry/logs {#tests-e2e-opentelemetry-logs}

# Documentation: logs

**Path**: `tests/e2e/opentelemetry/logs`

## Purpose

Directory containing files related to logs

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.108747*


---



# Chapter: tests/e2e/opentelemetry/metrics {#tests-e2e-opentelemetry-metrics}

# Documentation: metrics

**Path**: `tests/e2e/opentelemetry/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.rs`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.111890*


---



# Chapter: tests/e2e/opentelemetry-common {#tests-e2e-opentelemetry-common}

# Documentation: opentelemetry-common

**Path**: `tests/e2e/opentelemetry-common`

## Purpose

Directory containing files related to opentelemetry-common

## Contents Overview

File types in this directory:
- `.Dockerfile`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.115693*


---



# Chapter: tests/e2e/opentelemetry-logs {#tests-e2e-opentelemetry-logs}

# Documentation: opentelemetry-logs

**Path**: `tests/e2e/opentelemetry-logs`

## Purpose

Directory containing files related to opentelemetry-logs

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.120022*


---



# Chapter: tests/e2e/opentelemetry-metrics {#tests-e2e-opentelemetry-metrics}

# Documentation: opentelemetry-metrics

**Path**: `tests/e2e/opentelemetry-metrics`

## Purpose

Directory containing files related to opentelemetry-metrics

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.124148*


---



# Chapter: tests/integration/amqp {#tests-integration-amqp}

# Documentation: amqp

**Path**: `tests/integration/amqp`

## Purpose

Directory containing files related to amqp

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.174885*


---



# Chapter: tests/integration/appsignal {#tests-integration-appsignal}

# Documentation: appsignal

**Path**: `tests/integration/appsignal`

## Purpose

Directory containing files related to appsignal

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.178627*


---



# Chapter: tests/integration/aws {#tests-integration-aws}

# Documentation: aws

**Path**: `tests/integration/aws`

## Purpose

Directory containing files related to aws

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.182587*


---



# Chapter: tests/integration/axiom {#tests-integration-axiom}

# Documentation: axiom

**Path**: `tests/integration/axiom`

## Purpose

Directory containing files related to axiom

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.185443*


---



# Chapter: tests/integration/azure {#tests-integration-azure}

# Documentation: azure

**Path**: `tests/integration/azure`

## Purpose

Directory containing files related to azure

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.188428*


---



# Chapter: tests/integration/clickhouse {#tests-integration-clickhouse}

# Documentation: clickhouse

**Path**: `tests/integration/clickhouse`

## Purpose

Directory containing files related to clickhouse

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.191332*


---



# Chapter: tests/integration/databend/data {#tests-integration-databend-data}

# Documentation: data

**Path**: `tests/integration/databend/data`

## Purpose

Directory containing files related to data

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.200029*


---



# Chapter: tests/integration/databend/data/miniodat/databend {#tests-integration-databend-data-miniodat-databend}

# Documentation: databend

**Path**: `tests/integration/databend/data/miniodat/databend`

## Purpose

Directory containing files related to databend

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.207607*


---



# Chapter: tests/integration/databend/data/miniodat {#tests-integration-databend-data-miniodat}

# Documentation: miniodat

**Path**: `tests/integration/databend/data/miniodat`

## Purpose

Directory containing files related to miniodat

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.203390*


---



# Chapter: tests/integration/databend {#tests-integration-databend}

# Documentation: databend

**Path**: `tests/integration/databend`

## Purpose

Directory containing files related to databend

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.196719*


---



# Chapter: tests/integration/datadog-agent {#tests-integration-datadog-agent}

# Documentation: datadog-agent

**Path**: `tests/integration/datadog-agent`

## Purpose

Directory containing files related to datadog-agent

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.211427*


---



# Chapter: tests/integration/datadog-logs {#tests-integration-datadog-logs}

# Documentation: datadog-logs

**Path**: `tests/integration/datadog-logs`

## Purpose

Directory containing files related to datadog-logs

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.214238*


---



# Chapter: tests/integration/datadog-metrics {#tests-integration-datadog-metrics}

# Documentation: datadog-metrics

**Path**: `tests/integration/datadog-metrics`

## Purpose

Directory containing files related to datadog-metrics

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.217435*


---



# Chapter: tests/integration/datadog-traces {#tests-integration-datadog-traces}

# Documentation: datadog-traces

**Path**: `tests/integration/datadog-traces`

## Purpose

Directory containing files related to datadog-traces

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.220818*


---



# Chapter: tests/integration/dnstap/data {#tests-integration-dnstap-data}

# Documentation: data

**Path**: `tests/integration/dnstap/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.com`: 1 file(s)
- `.local`: 1 file(s)
- `.sh`: 2 file(s)
- `.template`: 1 file(s)
- `.txt`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.231652*


---



# Chapter: tests/integration/dnstap {#tests-integration-dnstap}

# Documentation: dnstap

**Path**: `tests/integration/dnstap`

## Purpose

Directory containing files related to dnstap

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.224910*


---



# Chapter: tests/integration {#tests-integration}

# Documentation: integration

**Path**: `tests/integration`

## Purpose

Directory containing files related to integration

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)
- `.rs`: 3 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.169839*


---



# Chapter: tests/integration/docker-logs {#tests-integration-docker-logs}

# Documentation: docker-logs

**Path**: `tests/integration/docker-logs`

## Purpose

Directory containing files related to docker-logs

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.235966*


---



# Chapter: tests/integration/elasticsearch {#tests-integration-elasticsearch}

# Documentation: elasticsearch

**Path**: `tests/integration/elasticsearch`

## Purpose

Directory containing files related to elasticsearch

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.238835*


---



# Chapter: tests/integration/eventstoredb {#tests-integration-eventstoredb}

# Documentation: eventstoredb

**Path**: `tests/integration/eventstoredb`

## Purpose

Directory containing files related to eventstoredb

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.241479*


---



# Chapter: tests/integration/fluent/data {#tests-integration-fluent-data}

# Documentation: data

**Path**: `tests/integration/fluent/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.conf`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.250225*


---



# Chapter: tests/integration/fluent {#tests-integration-fluent}

# Documentation: fluent

**Path**: `tests/integration/fluent`

## Purpose

Directory containing files related to fluent

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.245071*


---



# Chapter: tests/integration/gcp/config {#tests-integration-gcp-config}

# Documentation: config

**Path**: `tests/integration/gcp/config`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.json`: 2 file(s)
- `.pem`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.258798*


---



# Chapter: tests/integration/gcp {#tests-integration-gcp}

# Documentation: gcp

**Path**: `tests/integration/gcp`

## Purpose

Directory containing files related to gcp

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.254002*


---



# Chapter: tests/integration/greptimedb {#tests-integration-greptimedb}

# Documentation: greptimedb

**Path**: `tests/integration/greptimedb`

## Purpose

Directory containing files related to greptimedb

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.262471*


---



# Chapter: tests/integration/http-client/data/certs {#tests-integration-http-client-data-certs}

# Documentation: certs

**Path**: `tests/integration/http-client/data/certs`

## Purpose

Directory containing files related to certs

## Contents Overview

File types in this directory:
- `.pem`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.275821*


---



# Chapter: tests/integration/http-client/data {#tests-integration-http-client-data}

# Documentation: data

**Path**: `tests/integration/http-client/data`

## Purpose

Directory containing files related to data

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.273044*


---



# Chapter: tests/integration/http-client/data/serve {#tests-integration-http-client-data-serve}

# Documentation: serve

**Path**: `tests/integration/http-client/data/serve`

## Purpose

Directory containing files related to serve

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.281574*


---



# Chapter: tests/integration/http-client/data/serve/logs {#tests-integration-http-client-data-serve-logs}

# Documentation: logs

**Path**: `tests/integration/http-client/data/serve/logs`

## Purpose

Directory containing files related to logs

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.285632*


---



# Chapter: tests/integration/http-client/data/serve/metrics {#tests-integration-http-client-data-serve-metrics}

# Documentation: metrics

**Path**: `tests/integration/http-client/data/serve/metrics`

## Purpose

Directory containing files related to metrics

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.289081*


---



# Chapter: tests/integration/http-client/data/serve/traces {#tests-integration-http-client-data-serve-traces}

# Documentation: traces

**Path**: `tests/integration/http-client/data/serve/traces`

## Purpose

Directory containing files related to traces

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.292977*


---



# Chapter: tests/integration/http-client {#tests-integration-http-client}

# Documentation: http-client

**Path**: `tests/integration/http-client`

## Purpose

Directory containing files related to http-client

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.268301*


---



# Chapter: tests/integration/humio {#tests-integration-humio}

# Documentation: humio

**Path**: `tests/integration/humio`

## Purpose

Directory containing files related to humio

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.296497*


---



# Chapter: tests/integration/influxdb {#tests-integration-influxdb}

# Documentation: influxdb

**Path**: `tests/integration/influxdb`

## Purpose

Directory containing files related to influxdb

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.299358*


---



# Chapter: tests/integration/kafka {#tests-integration-kafka}

# Documentation: kafka

**Path**: `tests/integration/kafka`

## Purpose

Directory containing files related to kafka

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.302087*


---



# Chapter: tests/integration/logstash/data {#tests-integration-logstash-data}

# Documentation: data

**Path**: `tests/integration/logstash/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.conf`: 1 file(s)
- `.yml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.310036*


---



# Chapter: tests/integration/logstash {#tests-integration-logstash}

# Documentation: logstash

**Path**: `tests/integration/logstash`

## Purpose

Directory containing files related to logstash

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.306510*


---



# Chapter: tests/integration/loki {#tests-integration-loki}

# Documentation: loki

**Path**: `tests/integration/loki`

## Purpose

Directory containing files related to loki

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.313769*


---



# Chapter: tests/integration/mongodb {#tests-integration-mongodb}

# Documentation: mongodb

**Path**: `tests/integration/mongodb`

## Purpose

Directory containing files related to mongodb

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.317290*


---



# Chapter: tests/integration/mqtt {#tests-integration-mqtt}

# Documentation: mqtt

**Path**: `tests/integration/mqtt`

## Purpose

Directory containing files related to mqtt

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.320208*


---



# Chapter: tests/integration/nats/data {#tests-integration-nats-data}

# Documentation: data

**Path**: `tests/integration/nats/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.conf`: 5 file(s)
- `.creds`: 2 file(s)
- `.key`: 2 file(s)
- `.md`: 1 file(s)
- `.pem`: 4 file(s)

---
*Generated on 2025-11-19T02:19:58.336292*


---



# Chapter: tests/integration/nats {#tests-integration-nats}

# Documentation: nats

**Path**: `tests/integration/nats`

## Purpose

Directory containing files related to nats

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.324568*


---



# Chapter: tests/integration/nginx/data {#tests-integration-nginx-data}

# Documentation: data

**Path**: `tests/integration/nginx/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.conf`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.349371*


---



# Chapter: tests/integration/nginx {#tests-integration-nginx}

# Documentation: nginx

**Path**: `tests/integration/nginx`

## Purpose

Directory containing files related to nginx

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.344722*


---



# Chapter: tests/integration/opentelemetry {#tests-integration-opentelemetry}

# Documentation: opentelemetry

**Path**: `tests/integration/opentelemetry`

## Purpose

Directory containing files related to opentelemetry

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.354285*


---



# Chapter: tests/integration/postgres/data {#tests-integration-postgres-data}

# Documentation: data

**Path**: `tests/integration/postgres/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.sh`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.360879*


---



# Chapter: tests/integration/postgres {#tests-integration-postgres}

# Documentation: postgres

**Path**: `tests/integration/postgres`

## Purpose

Directory containing files related to postgres

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.357946*


---



# Chapter: tests/integration/prometheus {#tests-integration-prometheus}

# Documentation: prometheus

**Path**: `tests/integration/prometheus`

## Purpose

Directory containing files related to prometheus

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.364891*


---



# Chapter: tests/integration/pulsar {#tests-integration-pulsar}

# Documentation: pulsar

**Path**: `tests/integration/pulsar`

## Purpose

Directory containing files related to pulsar

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.368100*


---



# Chapter: tests/integration/redis {#tests-integration-redis}

# Documentation: redis

**Path**: `tests/integration/redis`

## Purpose

Directory containing files related to redis

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.371574*


---



# Chapter: tests/integration/shared/data {#tests-integration-shared-data}

# Documentation: data

**Path**: `tests/integration/shared/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.conf`: 1 file(s)
- `.crt`: 1 file(s)
- `.key`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.377696*


---



# Chapter: tests/integration/shared {#tests-integration-shared}

# Documentation: shared

**Path**: `tests/integration/shared`

## Purpose

Directory containing files related to shared

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.374069*


---



# Chapter: tests/integration/shutdown {#tests-integration-shutdown}

# Documentation: shutdown

**Path**: `tests/integration/shutdown`

## Purpose

Directory containing files related to shutdown

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.381052*


---



# Chapter: tests/integration/splunk {#tests-integration-splunk}

# Documentation: splunk

**Path**: `tests/integration/splunk`

## Purpose

Directory containing files related to splunk

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.383415*


---



# Chapter: tests/integration/webhdfs/data {#tests-integration-webhdfs-data}

# Documentation: data

**Path**: `tests/integration/webhdfs/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `.env`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.387923*


---



# Chapter: tests/integration/webhdfs {#tests-integration-webhdfs}

# Documentation: webhdfs

**Path**: `tests/integration/webhdfs`

## Purpose

Directory containing files related to webhdfs

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.385873*


---



# Chapter: tests/namespacing {#tests-namespacing}

# Documentation: namespacing

**Path**: `tests/namespacing`

## Purpose

Directory containing files related to namespacing

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.392573*


---



# Chapter: tests/namespacing/ignore-invalid {#tests-namespacing-ignore-invalid}

# Documentation: ignore-invalid

**Path**: `tests/namespacing/ignore-invalid`

## Purpose

Directory containing files related to ignore-invalid

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.396497*


---



# Chapter: tests/namespacing/ignore-invalid/foo {#tests-namespacing-ignore-invalid-foo}

# Documentation: foo

**Path**: `tests/namespacing/ignore-invalid/foo`

## Purpose

Directory containing files related to foo

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.398698*


---



# Chapter: tests/namespacing/ignore-invalid/sinks {#tests-namespacing-ignore-invalid-sinks}

# Documentation: sinks

**Path**: `tests/namespacing/ignore-invalid/sinks`

## Purpose

Directory containing files related to sinks

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.401180*


---



# Chapter: tests/namespacing/ignore-invalid/sources {#tests-namespacing-ignore-invalid-sources}

# Documentation: sources

**Path**: `tests/namespacing/ignore-invalid/sources`

## Purpose

Directory containing files related to sources

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.404326*


---



# Chapter: tests/namespacing/ignore-invalid/tests {#tests-namespacing-ignore-invalid-tests}

# Documentation: tests

**Path**: `tests/namespacing/ignore-invalid/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.406452*


---



# Chapter: tests/namespacing/ignore-invalid/transforms {#tests-namespacing-ignore-invalid-transforms}

# Documentation: transforms

**Path**: `tests/namespacing/ignore-invalid/transforms`

## Purpose

Directory containing files related to transforms

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.408571*


---



# Chapter: tests/namespacing/success {#tests-namespacing-success}

# Documentation: success

**Path**: `tests/namespacing/success`

## Purpose

Directory containing files related to success

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.412887*


---



# Chapter: tests/namespacing/success/sinks {#tests-namespacing-success-sinks}

# Documentation: sinks

**Path**: `tests/namespacing/success/sinks`

## Purpose

Directory containing files related to sinks

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.415168*


---



# Chapter: tests/namespacing/success/sources {#tests-namespacing-success-sources}

# Documentation: sources

**Path**: `tests/namespacing/success/sources`

## Purpose

Directory containing files related to sources

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.417933*


---



# Chapter: tests/namespacing/success/tests {#tests-namespacing-success-tests}

# Documentation: tests

**Path**: `tests/namespacing/success/tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.420313*


---



# Chapter: tests/namespacing/success/transforms {#tests-namespacing-success-transforms}

# Documentation: transforms

**Path**: `tests/namespacing/success/transforms`

## Purpose

Directory containing files related to transforms

## Contents Overview

File types in this directory:
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.422559*


---



# Chapter: tests/validation/components {#tests-validation-components}

# Documentation: components

**Path**: `tests/validation/components`

## Purpose

Directory containing files related to components

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.430277*


---



# Chapter: tests/validation/components/sinks {#tests-validation-components-sinks}

# Documentation: sinks

**Path**: `tests/validation/components/sinks`

## Purpose

Directory containing files related to sinks

## Contents Overview

File types in this directory:
- `.yaml`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.433694*


---



# Chapter: tests/validation/components/sources {#tests-validation-components-sources}

# Documentation: sources

**Path**: `tests/validation/components/sources`

## Purpose

Directory containing files related to sources

## Contents Overview

File types in this directory:
- `.yaml`: 4 file(s)

---
*Generated on 2025-11-19T02:19:58.437984*


---



# Chapter: tests/validation {#tests-validation}

# Documentation: validation

**Path**: `tests/validation`

## Purpose

Directory containing files related to validation

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.426487*


---



# Chapter: tilt {#tilt}

# Documentation: tilt

**Path**: `tilt`

## Purpose

Directory containing files related to tilt

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.440609*


---



# Chapter: tutorials {#tutorials}

# Documentation: tutorials

**Path**: `tutorials`

## Purpose

Directory containing files related to tutorials

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.442529*


---



# Chapter: tutorials/sinks {#tutorials-sinks}

# Documentation: sinks

**Path**: `tutorials/sinks`

## Purpose

Directory containing files related to sinks

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.444100*


---



# Chapter: vdev {#vdev}

# Documentation: vdev

**Path**: `vdev`

## Purpose

Directory containing files related to vdev

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)
- `.toml`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.450092*


---



# Chapter: vdev/src/commands/check {#vdev-src-commands-check}

# Documentation: check

**Path**: `vdev/src/commands/check`

## Purpose

Directory containing files related to check

## Contents Overview

File types in this directory:
- `.rs`: 10 file(s)

---
*Generated on 2025-11-19T02:19:58.477792*


---



# Chapter: vdev/src/commands/compose_tests {#vdev-src-commands-compose_tests}

# Documentation: compose_tests

**Path**: `vdev/src/commands/compose_tests`

## Purpose

Test files and test utilities

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:58.484239*


---



# Chapter: vdev/src/commands {#vdev-src-commands}

# Documentation: commands

**Path**: `vdev/src/commands`

## Purpose

Directory containing files related to commands

## Contents Overview

File types in this directory:
- `.rs`: 13 file(s)

---
*Generated on 2025-11-19T02:19:58.469230*


---



# Chapter: vdev/src/commands/e2e {#vdev-src-commands-e2e}

# Documentation: e2e

**Path**: `vdev/src/commands/e2e`

## Purpose

Directory containing files related to e2e

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:58.490031*


---



# Chapter: vdev/src/commands/integration {#vdev-src-commands-integration}

# Documentation: integration

**Path**: `vdev/src/commands/integration`

## Purpose

Directory containing files related to integration

## Contents Overview

File types in this directory:
- `.rs`: 7 file(s)

---
*Generated on 2025-11-19T02:19:58.496028*


---



# Chapter: vdev/src/commands/meta {#vdev-src-commands-meta}

# Documentation: meta

**Path**: `vdev/src/commands/meta`

## Purpose

Directory containing files related to meta

## Contents Overview

File types in this directory:
- `.rs`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.500432*


---



# Chapter: vdev/src/commands/release {#vdev-src-commands-release}

# Documentation: release

**Path**: `vdev/src/commands/release`

## Purpose

Directory containing files related to release

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:58.506225*


---



# Chapter: vdev/src {#vdev-src}

# Documentation: src

**Path**: `vdev/src`

## Purpose

Source code directory containing the main implementation

## Contents Overview

File types in this directory:
- `.rs`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.457651*


---



# Chapter: vdev/src/testing {#vdev-src-testing}

# Documentation: testing

**Path**: `vdev/src/testing`

## Purpose

Directory containing files related to testing

## Contents Overview

File types in this directory:
- `.rs`: 6 file(s)

---
*Generated on 2025-11-19T02:19:58.512226*


---



# Chapter: vdev/src/utils {#vdev-src-utils}

# Documentation: utils

**Path**: `vdev/src/utils`

## Purpose

Directory containing files related to utils

## Contents Overview

File types in this directory:
- `.rs`: 9 file(s)

---
*Generated on 2025-11-19T02:19:58.519364*


---



# Chapter: website/assets/css {#website-assets-css}

# Documentation: css

**Path**: `website/assets/css`

## Purpose

Directory containing files related to css

## Contents Overview

File types in this directory:
- `.css`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.607219*


---



# Chapter: website/assets {#website-assets}

# Documentation: assets

**Path**: `website/assets`

## Purpose

Directory containing files related to assets

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.605432*


---



# Chapter: website/assets/js {#website-assets-js}

# Documentation: js

**Path**: `website/assets/js`

## Purpose

Directory containing files related to js

## Contents Overview

File types in this directory:
- `.js`: 5 file(s)
- `.json`: 2 file(s)
- `.tsx`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.612432*


---



# Chapter: website/assets/sass {#website-assets-sass}

# Documentation: sass

**Path**: `website/assets/sass`

## Purpose

Directory containing files related to sass

## Contents Overview

File types in this directory:
- `.sass`: 6 file(s)

---
*Generated on 2025-11-19T02:19:58.618092*


---



# Chapter: website/content {#website-content}

# Documentation: content

**Path**: `website/content`

## Purpose

Directory containing files related to content

## Contents Overview


---
*Generated on 2025-11-19T02:19:58.641991*


---



# Chapter: website/content/en/blog {#website-content-en-blog}

# Documentation: blog

**Path**: `website/content/en/blog`

## Purpose

Directory containing files related to blog

## Contents Overview

File types in this directory:
- `.md`: 12 file(s)

---
*Generated on 2025-11-19T02:19:58.675390*


---



# Chapter: website/content/en/community {#website-content-en-community}

# Documentation: community

**Path**: `website/content/en/community`

## Purpose

Directory containing files related to community

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.680993*


---



# Chapter: website/content/en/components {#website-content-en-components}

# Documentation: components

**Path**: `website/content/en/components`

## Purpose

Directory containing files related to components

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.683346*


---



# Chapter: website/content/en {#website-content-en}

# Documentation: en

**Path**: `website/content/en`

## Purpose

Directory containing files related to en

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.666875*


---



# Chapter: website/content/en/docs/administration {#website-content-en-docs-administration}

# Documentation: administration

**Path**: `website/content/en/docs/administration`

## Purpose

Directory containing files related to administration

## Contents Overview

File types in this directory:
- `.md`: 5 file(s)

---
*Generated on 2025-11-19T02:19:58.704352*


---



# Chapter: website/content/en/docs/administration/optimization {#website-content-en-docs-administration-optimization}

# Documentation: optimization

**Path**: `website/content/en/docs/administration/optimization`

## Purpose

Directory containing files related to optimization

## Contents Overview

File types in this directory:
- `.md`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.708786*


---



# Chapter: website/content/en/docs/architecture/data-model {#website-content-en-docs-architecture-data-model}

# Documentation: data-model

**Path**: `website/content/en/docs/architecture/data-model`

## Purpose

Directory containing files related to data-model

## Contents Overview

File types in this directory:
- `.md`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.722088*


---



# Chapter: website/content/en/docs/architecture {#website-content-en-docs-architecture}

# Documentation: architecture

**Path**: `website/content/en/docs/architecture`

## Purpose

Directory containing files related to architecture

## Contents Overview

File types in this directory:
- `.md`: 8 file(s)

---
*Generated on 2025-11-19T02:19:58.716189*


---



# Chapter: website/content/en/docs {#website-content-en-docs}

# Documentation: docs

**Path**: `website/content/en/docs`

## Purpose

Documentation files

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.698783*


---



# Chapter: website/content/en/docs/introduction {#website-content-en-docs-introduction}

# Documentation: introduction

**Path**: `website/content/en/docs/introduction`

## Purpose

Directory containing files related to introduction

## Contents Overview

File types in this directory:
- `.md`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.726065*


---



# Chapter: website/content/en/docs/reference/configuration {#website-content-en-docs-reference-configuration}

# Documentation: configuration

**Path**: `website/content/en/docs/reference/configuration`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.md`: 5 file(s)

---
*Generated on 2025-11-19T02:19:58.747851*


---



# Chapter: website/content/en/docs/reference/configuration/sinks {#website-content-en-docs-reference-configuration-sinks}

# Documentation: sinks

**Path**: `website/content/en/docs/reference/configuration/sinks`

## Purpose

Directory containing files related to sinks

## Contents Overview

File types in this directory:
- `.md`: 60 file(s)

---
*Generated on 2025-11-19T02:19:58.789670*


---



# Chapter: website/content/en/docs/reference/configuration/sources {#website-content-en-docs-reference-configuration-sources}

# Documentation: sources

**Path**: `website/content/en/docs/reference/configuration/sources`

## Purpose

Directory containing files related to sources

## Contents Overview

File types in this directory:
- `.md`: 47 file(s)

---
*Generated on 2025-11-19T02:19:58.836044*


---



# Chapter: website/content/en/docs/reference/configuration/transforms {#website-content-en-docs-reference-configuration-transforms}

# Documentation: transforms

**Path**: `website/content/en/docs/reference/configuration/transforms`

## Purpose

Directory containing files related to transforms

## Contents Overview

File types in this directory:
- `.md`: 18 file(s)

---
*Generated on 2025-11-19T02:19:58.860531*


---



# Chapter: website/content/en/docs/reference {#website-content-en-docs-reference}

# Documentation: reference

**Path**: `website/content/en/docs/reference`

## Purpose

Directory containing files related to reference

## Contents Overview

File types in this directory:
- `.md`: 5 file(s)

---
*Generated on 2025-11-19T02:19:58.736955*


---



# Chapter: website/content/en/docs/reference/vrl {#website-content-en-docs-reference-vrl}

# Documentation: vrl

**Path**: `website/content/en/docs/reference/vrl`

## Purpose

Directory containing files related to vrl

## Contents Overview

File types in this directory:
- `.md`: 5 file(s)

---
*Generated on 2025-11-19T02:19:58.869267*


---



# Chapter: website/content/en/docs/setup/deployment {#website-content-en-docs-setup-deployment}

# Documentation: deployment

**Path**: `website/content/en/docs/setup/deployment`

## Purpose

Directory containing files related to deployment

## Contents Overview

File types in this directory:
- `.md`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.881611*


---



# Chapter: website/content/en/docs/setup {#website-content-en-docs-setup}

# Documentation: setup

**Path**: `website/content/en/docs/setup`

## Purpose

Directory containing files related to setup

## Contents Overview

File types in this directory:
- `.md`: 2 file(s)

---
*Generated on 2025-11-19T02:19:58.877145*


---



# Chapter: website/content/en/docs/setup/going-to-prod/arch {#website-content-en-docs-setup-going-to-prod-arch}

# Documentation: arch

**Path**: `website/content/en/docs/setup/going-to-prod/arch`

## Purpose

Directory containing files related to arch

## Contents Overview

File types in this directory:
- `.md`: 4 file(s)

---
*Generated on 2025-11-19T02:19:58.895779*


---



# Chapter: website/content/en/docs/setup/going-to-prod {#website-content-en-docs-setup-going-to-prod}

# Documentation: going-to-prod

**Path**: `website/content/en/docs/setup/going-to-prod`

## Purpose

Directory containing files related to going-to-prod

## Contents Overview

File types in this directory:
- `.md`: 6 file(s)

---
*Generated on 2025-11-19T02:19:58.888631*


---



# Chapter: website/content/en/docs/setup/installation {#website-content-en-docs-setup-installation}

# Documentation: installation

**Path**: `website/content/en/docs/setup/installation`

## Purpose

Directory containing files related to installation

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.902397*


---



# Chapter: website/content/en/docs/setup/installation/manual {#website-content-en-docs-setup-installation-manual}

# Documentation: manual

**Path**: `website/content/en/docs/setup/installation/manual`

## Purpose

Directory containing files related to manual

## Contents Overview

File types in this directory:
- `.md`: 4 file(s)

---
*Generated on 2025-11-19T02:19:58.906983*


---



# Chapter: website/content/en/docs/setup/installation/operating-systems {#website-content-en-docs-setup-installation-operating-systems}

# Documentation: operating-systems

**Path**: `website/content/en/docs/setup/installation/operating-systems`

## Purpose

Directory containing files related to operating-systems

## Contents Overview

File types in this directory:
- `.md`: 11 file(s)

---
*Generated on 2025-11-19T02:19:58.917391*


---



# Chapter: website/content/en/docs/setup/installation/package-managers {#website-content-en-docs-setup-installation-package-managers}

# Documentation: package-managers

**Path**: `website/content/en/docs/setup/installation/package-managers`

## Purpose

Directory containing files related to package-managers

## Contents Overview

File types in this directory:
- `.md`: 10 file(s)

---
*Generated on 2025-11-19T02:19:58.927903*


---



# Chapter: website/content/en/docs/setup/installation/platforms {#website-content-en-docs-setup-installation-platforms}

# Documentation: platforms

**Path**: `website/content/en/docs/setup/installation/platforms`

## Purpose

Directory containing files related to platforms

## Contents Overview

File types in this directory:
- `.md`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.934718*


---



# Chapter: website/content/en/download {#website-content-en-download}

# Documentation: download

**Path**: `website/content/en/download`

## Purpose

Directory containing files related to download

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.938149*


---



# Chapter: website/content/en/guides/advanced {#website-content-en-guides-advanced}

# Documentation: advanced

**Path**: `website/content/en/guides/advanced`

## Purpose

Directory containing files related to advanced

## Contents Overview

File types in this directory:
- `.md`: 4 file(s)

---
*Generated on 2025-11-19T02:19:58.947646*


---



# Chapter: website/content/en/guides/aws {#website-content-en-guides-aws}

# Documentation: aws

**Path**: `website/content/en/guides/aws`

## Purpose

Directory containing files related to aws

## Contents Overview

File types in this directory:
- `.md`: 4 file(s)

---
*Generated on 2025-11-19T02:19:58.953059*


---



# Chapter: website/content/en/guides/developer {#website-content-en-guides-developer}

# Documentation: developer

**Path**: `website/content/en/guides/developer`

## Purpose

Directory containing files related to developer

## Contents Overview

File types in this directory:
- `.md`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.958049*


---



# Chapter: website/content/en/guides {#website-content-en-guides}

# Documentation: guides

**Path**: `website/content/en/guides`

## Purpose

Directory containing files related to guides

## Contents Overview

File types in this directory:
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:58.943437*


---



# Chapter: website/content/en/guides/getting-started {#website-content-en-guides-getting-started}

# Documentation: getting-started

**Path**: `website/content/en/guides/getting-started`

## Purpose

Directory containing files related to getting-started

## Contents Overview

File types in this directory:
- `.md`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.963442*


---



# Chapter: website/content/en/guides/level-up {#website-content-en-guides-level-up}

# Documentation: level-up

**Path**: `website/content/en/guides/level-up`

## Purpose

Directory containing files related to level-up

## Contents Overview

File types in this directory:
- `.md`: 7 file(s)

---
*Generated on 2025-11-19T02:19:58.969639*


---



# Chapter: website/content/en/highlights {#website-content-en-highlights}

# Documentation: highlights

**Path**: `website/content/en/highlights`

## Purpose

Directory containing files related to highlights

## Contents Overview

File types in this directory:
- `.md`: 156 file(s)

---
*Generated on 2025-11-19T02:19:59.051214*


---



# Chapter: website/content/en/releases {#website-content-en-releases}

# Documentation: releases

**Path**: `website/content/en/releases`

## Purpose

Directory containing files related to releases

## Contents Overview

File types in this directory:
- `.md`: 98 file(s)

---
*Generated on 2025-11-19T02:19:59.141009*


---



# Chapter: website/cue {#website-cue}

# Documentation: cue

**Path**: `website/cue`

## Purpose

Directory containing files related to cue

## Contents Overview

File types in this directory:
- `.cue`: 1 file(s)
- `.md`: 1 file(s)

---
*Generated on 2025-11-19T02:19:59.194224*


---



# Chapter: website/cue/reference/administration {#website-cue-reference-administration}

# Documentation: administration

**Path**: `website/cue/reference/administration`

## Purpose

Directory containing files related to administration

## Contents Overview

File types in this directory:
- `.cue`: 10 file(s)

---
*Generated on 2025-11-19T02:19:59.252830*


---



# Chapter: website/cue/reference/administration/interfaces {#website-cue-reference-administration-interfaces}

# Documentation: interfaces

**Path**: `website/cue/reference/administration/interfaces`

## Purpose

Directory containing files related to interfaces

## Contents Overview

File types in this directory:
- `.cue`: 11 file(s)

---
*Generated on 2025-11-19T02:19:59.266334*


---



# Chapter: website/cue/reference/administration/interfaces/role_implementations {#website-cue-reference-administration-interfaces-role_implementations}

# Documentation: role_implementations

**Path**: `website/cue/reference/administration/interfaces/role_implementations`

## Purpose

Directory containing files related to role_implementations

## Contents Overview

File types in this directory:
- `.cue`: 4 file(s)

---
*Generated on 2025-11-19T02:19:59.273676*


---



# Chapter: website/cue/reference/administration/operating_systems {#website-cue-reference-administration-operating_systems}

# Documentation: operating_systems

**Path**: `website/cue/reference/administration/operating_systems`

## Purpose

Directory containing files related to operating_systems

## Contents Overview

File types in this directory:
- `.cue`: 9 file(s)

---
*Generated on 2025-11-19T02:19:59.282180*


---



# Chapter: website/cue/reference/administration/package_managers {#website-cue-reference-administration-package_managers}

# Documentation: package_managers

**Path**: `website/cue/reference/administration/package_managers`

## Purpose

Directory containing files related to package_managers

## Contents Overview

File types in this directory:
- `.cue`: 8 file(s)

---
*Generated on 2025-11-19T02:19:59.290608*


---



# Chapter: website/cue/reference/administration/roles {#website-cue-reference-administration-roles}

# Documentation: roles

**Path**: `website/cue/reference/administration/roles`

## Purpose

Directory containing files related to roles

## Contents Overview

File types in this directory:
- `.cue`: 2 file(s)

---
*Generated on 2025-11-19T02:19:59.295062*


---



# Chapter: website/cue/reference/administration/topologies {#website-cue-reference-administration-topologies}

# Documentation: topologies

**Path**: `website/cue/reference/administration/topologies`

## Purpose

Directory containing files related to topologies

## Contents Overview

File types in this directory:
- `.cue`: 3 file(s)

---
*Generated on 2025-11-19T02:19:59.299390*


---



# Chapter: website/cue/reference/components {#website-cue-reference-components}

# Documentation: components

**Path**: `website/cue/reference/components`

## Purpose

Directory containing files related to components

## Contents Overview

File types in this directory:
- `.cue`: 8 file(s)

---
*Generated on 2025-11-19T02:19:59.316480*


---



# Chapter: website/cue/reference/components/generated {#website-cue-reference-components-generated}

# Documentation: generated

**Path**: `website/cue/reference/components/generated`

## Purpose

Directory containing files related to generated

## Contents Overview

File types in this directory:
- `.cue`: 3 file(s)

---
*Generated on 2025-11-19T02:19:59.322871*


---



# Chapter: website/cue/reference/components/sinks {#website-cue-reference-components-sinks}

# Documentation: sinks

**Path**: `website/cue/reference/components/sinks`

## Purpose

Directory containing files related to sinks

## Contents Overview

File types in this directory:
- `.cue`: 66 file(s)

---
*Generated on 2025-11-19T02:19:59.366297*


---



# Chapter: website/cue/reference/components/sinks/generated {#website-cue-reference-components-sinks-generated}

# Documentation: generated

**Path**: `website/cue/reference/components/sinks/generated`

## Purpose

Directory containing files related to generated

## Contents Overview

File types in this directory:
- `.cue`: 63 file(s)

---
*Generated on 2025-11-19T02:19:59.429055*


---



# Chapter: website/cue/reference/components/sources {#website-cue-reference-components-sources}

# Documentation: sources

**Path**: `website/cue/reference/components/sources`

## Purpose

Directory containing files related to sources

## Contents Overview

File types in this directory:
- `.cue`: 46 file(s)

---
*Generated on 2025-11-19T02:19:59.485880*


---



# Chapter: website/cue/reference/components/sources/generated {#website-cue-reference-components-sources-generated}

# Documentation: generated

**Path**: `website/cue/reference/components/sources/generated`

## Purpose

Directory containing files related to generated

## Contents Overview

File types in this directory:
- `.cue`: 49 file(s)

---
*Generated on 2025-11-19T02:19:59.532296*


---



# Chapter: website/cue/reference/components/transforms {#website-cue-reference-components-transforms}

# Documentation: transforms

**Path**: `website/cue/reference/components/transforms`

## Purpose

Directory containing files related to transforms

## Contents Overview

File types in this directory:
- `.cue`: 17 file(s)

---
*Generated on 2025-11-19T02:19:59.558442*


---



# Chapter: website/cue/reference/components/transforms/generated {#website-cue-reference-components-transforms-generated}

# Documentation: generated

**Path**: `website/cue/reference/components/transforms/generated`

## Purpose

Directory containing files related to generated

## Contents Overview

File types in this directory:
- `.cue`: 17 file(s)

---
*Generated on 2025-11-19T02:19:59.573736*


---



# Chapter: website/cue/reference/data_model {#website-cue-reference-data_model}

# Documentation: data_model

**Path**: `website/cue/reference/data_model`

## Purpose

Directory containing files related to data_model

## Contents Overview

File types in this directory:
- `.cue`: 1 file(s)

---
*Generated on 2025-11-19T02:19:59.579730*


---



# Chapter: website/cue/reference {#website-cue-reference}

# Documentation: reference

**Path**: `website/cue/reference`

## Purpose

Directory containing files related to reference

## Contents Overview

File types in this directory:
- `.cue`: 14 file(s)

---
*Generated on 2025-11-19T02:19:59.235785*


---



# Chapter: website/cue/reference/generated {#website-cue-reference-generated}

# Documentation: generated

**Path**: `website/cue/reference/generated`

## Purpose

Directory containing files related to generated

## Contents Overview

File types in this directory:
- `.cue`: 2 file(s)

---
*Generated on 2025-11-19T02:19:59.582641*


---



# Chapter: website/cue/reference/releases {#website-cue-reference-releases}

# Documentation: releases

**Path**: `website/cue/reference/releases`

## Purpose

Directory containing files related to releases

## Contents Overview

File types in this directory:
- `.cue`: 97 file(s)

---
*Generated on 2025-11-19T02:19:59.634924*


---



# Chapter: website/cue/reference/remap/concepts {#website-cue-reference-remap-concepts}

# Documentation: concepts

**Path**: `website/cue/reference/remap/concepts`

## Purpose

Directory containing files related to concepts

## Contents Overview

File types in this directory:
- `.cue`: 8 file(s)

---
*Generated on 2025-11-19T02:19:59.690863*


---



# Chapter: website/cue/reference/remap {#website-cue-reference-remap}

# Documentation: remap

**Path**: `website/cue/reference/remap`

## Purpose

Directory containing files related to remap

## Contents Overview

File types in this directory:
- `.cue`: 8 file(s)

---
*Generated on 2025-11-19T02:19:59.682232*


---



# Chapter: website/cue/reference/remap/errors {#website-cue-reference-remap-errors}

# Documentation: errors

**Path**: `website/cue/reference/remap/errors`

## Purpose

Directory containing files related to errors

## Contents Overview

File types in this directory:
- `.cue`: 49 file(s)

---
*Generated on 2025-11-19T02:19:59.720790*


---



# Chapter: website/cue/reference/remap/expressions {#website-cue-reference-remap-expressions}

# Documentation: expressions

**Path**: `website/cue/reference/remap/expressions`

## Purpose

Directory containing files related to expressions

## Contents Overview

File types in this directory:
- `.cue`: 12 file(s)

---
*Generated on 2025-11-19T02:19:59.738936*


---



# Chapter: website/cue/reference/remap/features {#website-cue-reference-remap-features}

# Documentation: features

**Path**: `website/cue/reference/remap/features`

## Purpose

Directory containing files related to features

## Contents Overview

File types in this directory:
- `.cue`: 9 file(s)

---
*Generated on 2025-11-19T02:19:59.748479*


---



# Chapter: website/cue/reference/remap/functions {#website-cue-reference-remap-functions}

# Documentation: functions

**Path**: `website/cue/reference/remap/functions`

## Purpose

Directory containing files related to functions

## Contents Overview

File types in this directory:
- `.cue`: 200 file(s)

---
*Generated on 2025-11-19T02:19:59.860307*


---



# Chapter: website/cue/reference/remap/literals {#website-cue-reference-remap-literals}

# Documentation: literals

**Path**: `website/cue/reference/remap/literals`

## Purpose

Directory containing files related to literals

## Contents Overview

File types in this directory:
- `.cue`: 9 file(s)

---
*Generated on 2025-11-19T02:19:59.905888*


---



# Chapter: website/cue/reference/remap/principles {#website-cue-reference-remap-principles}

# Documentation: principles

**Path**: `website/cue/reference/remap/principles`

## Purpose

Directory containing files related to principles

## Contents Overview

File types in this directory:
- `.cue`: 2 file(s)

---
*Generated on 2025-11-19T02:19:59.910691*


---



# Chapter: website/cue/reference/remap/syntax {#website-cue-reference-remap-syntax}

# Documentation: syntax

**Path**: `website/cue/reference/remap/syntax`

## Purpose

Directory containing files related to syntax

## Contents Overview

File types in this directory:
- `.cue`: 4 file(s)

---
*Generated on 2025-11-19T02:19:59.914975*


---



# Chapter: website/cue/reference/services {#website-cue-reference-services}

# Documentation: services

**Path**: `website/cue/reference/services`

## Purpose

Directory containing files related to services

## Contents Overview

File types in this directory:
- `.cue`: 76 file(s)

---
*Generated on 2025-11-19T02:19:59.954458*


---



# Chapter: website/custom-headers {#website-custom-headers}

# Documentation: custom-headers

**Path**: `website/custom-headers`

## Purpose

Directory containing files related to custom-headers

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:59.970316*


---



# Chapter: website/data {#website-data}

# Documentation: data

**Path**: `website/data`

## Purpose

Directory containing files related to data

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:19:59.972135*


---



# Chapter: website {#website}

# Documentation: website

**Path**: `website`

## Purpose

Directory containing files related to website

## Contents Overview

File types in this directory:
- `.example`: 1 file(s)
- `.js`: 3 file(s)
- `.json`: 5 file(s)
- `.lock`: 2 file(s)
- `.md`: 1 file(s)
- `.toml`: 1 file(s)
- `no-ext`: 3 file(s)

---
*Generated on 2025-11-19T02:19:58.597595*


---



# Chapter: website/layouts/_default/_markup {#website-layouts-_default-_markup}

# Documentation: _markup

**Path**: `website/layouts/_default/_markup`

## Purpose

Directory containing files related to _markup

## Contents Overview

File types in this directory:
- `.html`: 2 file(s)

---
*Generated on 2025-11-19T02:19:59.997935*


---



# Chapter: website/layouts/_default {#website-layouts-_default}

# Documentation: _default

**Path**: `website/layouts/_default`

## Purpose

Directory containing files related to _default

## Contents Overview

File types in this directory:
- `.html`: 6 file(s)
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:19:59.994067*


---



# Chapter: website/layouts/blog {#website-layouts-blog}

# Documentation: blog

**Path**: `website/layouts/blog`

## Purpose

Directory containing files related to blog

## Contents Overview

File types in this directory:
- `.html`: 2 file(s)

---
*Generated on 2025-11-19T02:20:00.000716*


---



# Chapter: website/layouts/community {#website-layouts-community}

# Documentation: community

**Path**: `website/layouts/community`

## Purpose

Directory containing files related to community

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.003217*


---



# Chapter: website/layouts/components {#website-layouts-components}

# Documentation: components

**Path**: `website/layouts/components`

## Purpose

Directory containing files related to components

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.005395*


---



# Chapter: website/layouts {#website-layouts}

# Documentation: layouts

**Path**: `website/layouts`

## Purpose

Directory containing files related to layouts

## Contents Overview

File types in this directory:
- `.html`: 2 file(s)
- `.redirects`: 1 file(s)

---
*Generated on 2025-11-19T02:19:59.988184*


---



# Chapter: website/layouts/docs {#website-layouts-docs}

# Documentation: docs

**Path**: `website/layouts/docs`

## Purpose

Documentation files

## Contents Overview

File types in this directory:
- `.html`: 3 file(s)

---
*Generated on 2025-11-19T02:20:00.008577*


---



# Chapter: website/layouts/download {#website-layouts-download}

# Documentation: download

**Path**: `website/layouts/download`

## Purpose

Directory containing files related to download

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.011128*


---



# Chapter: website/layouts/guides {#website-layouts-guides}

# Documentation: guides

**Path**: `website/layouts/guides`

## Purpose

Directory containing files related to guides

## Contents Overview

File types in this directory:
- `.html`: 4 file(s)

---
*Generated on 2025-11-19T02:20:00.014784*


---



# Chapter: website/layouts/highlights {#website-layouts-highlights}

# Documentation: highlights

**Path**: `website/layouts/highlights`

## Purpose

Directory containing files related to highlights

## Contents Overview

File types in this directory:
- `.html`: 4 file(s)

---
*Generated on 2025-11-19T02:20:00.018995*


---



# Chapter: website/layouts/partials/blog {#website-layouts-partials-blog}

# Documentation: blog

**Path**: `website/layouts/partials/blog`

## Purpose

Directory containing files related to blog

## Contents Overview

File types in this directory:
- `.html`: 2 file(s)

---
*Generated on 2025-11-19T02:20:00.050422*


---



# Chapter: website/layouts/partials/community {#website-layouts-partials-community}

# Documentation: community

**Path**: `website/layouts/partials/community`

## Purpose

Directory containing files related to community

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.053515*


---



# Chapter: website/layouts/partials/components {#website-layouts-partials-components}

# Documentation: components

**Path**: `website/layouts/partials/components`

## Purpose

Directory containing files related to components

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.055980*


---



# Chapter: website/layouts/partials {#website-layouts-partials}

# Documentation: partials

**Path**: `website/layouts/partials`

## Purpose

Directory containing files related to partials

## Contents Overview

File types in this directory:
- `.html`: 27 file(s)

---
*Generated on 2025-11-19T02:20:00.042135*


---



# Chapter: website/layouts/partials/docs {#website-layouts-partials-docs}

# Documentation: docs

**Path**: `website/layouts/partials/docs`

## Purpose

Documentation files

## Contents Overview

File types in this directory:
- `.html`: 9 file(s)

---
*Generated on 2025-11-19T02:20:00.062051*


---



# Chapter: website/layouts/partials/download {#website-layouts-partials-download}

# Documentation: download

**Path**: `website/layouts/partials/download`

## Purpose

Directory containing files related to download

## Contents Overview

File types in this directory:
- `.html`: 3 file(s)

---
*Generated on 2025-11-19T02:20:00.066923*


---



# Chapter: website/layouts/partials/guides {#website-layouts-partials-guides}

# Documentation: guides

**Path**: `website/layouts/partials/guides`

## Purpose

Directory containing files related to guides

## Contents Overview

File types in this directory:
- `.html`: 3 file(s)

---
*Generated on 2025-11-19T02:20:00.072062*


---



# Chapter: website/layouts/partials/guides/integrate {#website-layouts-partials-guides-integrate}

# Documentation: integrate

**Path**: `website/layouts/partials/guides/integrate`

## Purpose

Directory containing files related to integrate

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.075682*


---



# Chapter: website/layouts/partials/highlights {#website-layouts-partials-highlights}

# Documentation: highlights

**Path**: `website/layouts/partials/highlights`

## Purpose

Directory containing files related to highlights

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.078012*


---



# Chapter: website/layouts/partials/home {#website-layouts-partials-home}

# Documentation: home

**Path**: `website/layouts/partials/home`

## Purpose

Directory containing files related to home

## Contents Overview

File types in this directory:
- `.html`: 9 file(s)

---
*Generated on 2025-11-19T02:20:00.083940*


---



# Chapter: website/layouts/partials/javascript {#website-layouts-partials-javascript}

# Documentation: javascript

**Path**: `website/layouts/partials/javascript`

## Purpose

Directory containing files related to javascript

## Contents Overview

File types in this directory:
- `.html`: 4 file(s)

---
*Generated on 2025-11-19T02:20:00.089136*


---



# Chapter: website/layouts/partials/navbar {#website-layouts-partials-navbar}

# Documentation: navbar

**Path**: `website/layouts/partials/navbar`

## Purpose

Directory containing files related to navbar

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.092004*


---



# Chapter: website/layouts/partials/releases {#website-layouts-partials-releases}

# Documentation: releases

**Path**: `website/layouts/partials/releases`

## Purpose

Directory containing files related to releases

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.094472*


---



# Chapter: website/layouts/releases {#website-layouts-releases}

# Documentation: releases

**Path**: `website/layouts/releases`

## Purpose

Directory containing files related to releases

## Contents Overview

File types in this directory:
- `.html`: 3 file(s)

---
*Generated on 2025-11-19T02:20:00.097687*


---



# Chapter: website/layouts/shortcodes/administration {#website-layouts-shortcodes-administration}

# Documentation: administration

**Path**: `website/layouts/shortcodes/administration`

## Purpose

Directory containing files related to administration

## Contents Overview

File types in this directory:
- `.html`: 4 file(s)

---
*Generated on 2025-11-19T02:20:00.121269*


---



# Chapter: website/layouts/shortcodes/api {#website-layouts-shortcodes-api}

# Documentation: api

**Path**: `website/layouts/shortcodes/api`

## Purpose

Directory containing files related to api

## Contents Overview

File types in this directory:
- `.html`: 2 file(s)

---
*Generated on 2025-11-19T02:20:00.124632*


---



# Chapter: website/layouts/shortcodes/cli {#website-layouts-shortcodes-cli}

# Documentation: cli

**Path**: `website/layouts/shortcodes/cli`

## Purpose

Directory containing files related to cli

## Contents Overview

File types in this directory:
- `.html`: 3 file(s)

---
*Generated on 2025-11-19T02:20:00.128358*


---



# Chapter: website/layouts/shortcodes/config {#website-layouts-shortcodes-config}

# Documentation: config

**Path**: `website/layouts/shortcodes/config`

## Purpose

Configuration files

## Contents Overview

File types in this directory:
- `.html`: 4 file(s)

---
*Generated on 2025-11-19T02:20:00.132821*


---



# Chapter: website/layouts/shortcodes {#website-layouts-shortcodes}

# Documentation: shortcodes

**Path**: `website/layouts/shortcodes`

## Purpose

Directory containing files related to shortcodes

## Contents Overview

File types in this directory:
- `.html`: 23 file(s)

---
*Generated on 2025-11-19T02:20:00.113746*


---



# Chapter: website/layouts/shortcodes/vrl {#website-layouts-shortcodes-vrl}

# Documentation: vrl

**Path**: `website/layouts/shortcodes/vrl`

## Purpose

Directory containing files related to vrl

## Contents Overview

File types in this directory:
- `.html`: 9 file(s)

---
*Generated on 2025-11-19T02:20:00.139956*


---



# Chapter: website/layouts/shortcodes/vrl/errors {#website-layouts-shortcodes-vrl-errors}

# Documentation: errors

**Path**: `website/layouts/shortcodes/vrl/errors`

## Purpose

Directory containing files related to errors

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.143614*


---



# Chapter: website/layouts/support {#website-layouts-support}

# Documentation: support

**Path**: `website/layouts/support`

## Purpose

Directory containing files related to support

## Contents Overview

File types in this directory:
- `.html`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.146458*


---



# Chapter: website/reports {#website-reports}

# Documentation: reports

**Path**: `website/reports`

## Purpose

Directory containing files related to reports

## Contents Overview

File types in this directory:
- `no-ext`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.148841*


---



# Chapter: website/scripts {#website-scripts}

# Documentation: scripts

**Path**: `website/scripts`

## Purpose

Utility scripts

## Contents Overview

File types in this directory:
- `.js`: 1 file(s)
- `.sh`: 1 file(s)
- `.ts`: 2 file(s)

---
*Generated on 2025-11-19T02:20:00.152141*


---



# Chapter: website/static {#website-static}

# Documentation: static

**Path**: `website/static`

## Purpose

Directory containing files related to static

## Contents Overview

File types in this directory:
- `.json`: 1 file(s)

---
*Generated on 2025-11-19T02:20:00.155079*


---



---
*Book generated on 2025-11-19T02:20:03.629850*
