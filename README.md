# مكتبة acsylla للغة APL

مكتبة acsylla للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `acsylla`.

## التثبيت

```
عمار مكتبة تحميل acsylla
```

أو من داخل مشروعك:

```apl
استورد acsylla
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `acsylla`، فلازم تكون متسطبة:

```
pip install acsylla
```

## الكلمات اللي بتضيفها

**191 عنصراً عربياً** (الدوال: 191، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `اكسيلا_أساس_SSL_فيريفي_أعلام` | `acsylla.base.SSLVerifyFlags` | دالة |
| `اكسيلا_أساس_اجريجات_ميتا` | `acsylla.base.AggregateMeta` | دالة |
| `اكسيلا_أساس_اجريجات_ميتا_اس_كقل_كويري` | `acsylla.base.AggregateMeta.as_cql_query` | دالة |
| `اكسيلا_أساس_باتش` | `acsylla.base.Batch` | دالة |
| `اكسيلا_أساس_باتش_أضف_ستاتيمينت` | `acsylla.base.Batch.add_statement` | دالة |
| `اكسيلا_أساس_باتش_ضبط_إعادة_محاولة_بوليسي` | `acsylla.base.Batch.set_retry_policy` | دالة |
| `اكسيلا_أساس_باتش_ضبط_تراسينج` | `acsylla.base.Batch.set_tracing` | دالة |
| `اكسيلا_أساس_باتش_ضبط_تيميستامب` | `acsylla.base.Batch.set_timestamp` | دالة |
| `اكسيلا_أساس_باتش_ضبط_ريكويست_مهلة` | `acsylla.base.Batch.set_request_timeout` | دالة |
| `اكسيلا_أساس_باتش_ضبط_سيريال_كونسيستينسي` | `acsylla.base.Batch.set_serial_consistency` | دالة |
| `اكسيلا_أساس_باتش_ضبط_كونسيستينسي` | `acsylla.base.Batch.set_consistency` | دالة |
| `اكسيلا_أساس_باتش_ضبط_هل_يديمبوتينت` | `acsylla.base.Batch.set_is_idempotent` | دالة |
| `اكسيلا_أساس_باتش_ضبط_يكسيكوتيون_بروفيل` | `acsylla.base.Batch.set_execution_profile` | دالة |
| `اكسيلا_أساس_بروتوكول_فيرسيون` | `acsylla.base.ProtocolVersion` | دالة |
| `اكسيلا_أساس_بريباريد_ستاتيمينت` | `acsylla.base.PreparedStatement` | دالة |
| `اكسيلا_أساس_بريباريد_ستاتيمينت_بيند` | `acsylla.base.PreparedStatement.bind` | دالة |
| `اكسيلا_أساس_بريباريد_ستاتيمينت_ضبط_يكسيكوتيون_بروفيل` | `acsylla.base.PreparedStatement.set_execution_profile` | دالة |
| `اكسيلا_أساس_تابل_ميتا` | `acsylla.base.TableMeta` | دالة |
| `اكسيلا_أساس_تابل_ميتا_اس_كقل_كويري` | `acsylla.base.TableMeta.as_cql_query` | دالة |
| `اكسيلا_أساس_دس_بلينتيكست_اوثينتيكاتور` | `acsylla.base.DsePlaintextAuthenticator` | دالة |
| `اكسيلا_أساس_دس_بلينتيكست_اوثينتيكاتور_بروكسي` | `acsylla.base.DsePlaintextAuthenticatorProxy` | دالة |
| `اكسيلا_أساس_دس_جسابي_اوثينتيكاتور` | `acsylla.base.DseGssapiAuthenticator` | دالة |
| `اكسيلا_أساس_دس_جسابي_اوثينتيكاتور_بروكسي` | `acsylla.base.DseGssapiAuthenticatorProxy` | دالة |
| `اكسيلا_أساس_رو` | `acsylla.base.Row` | دالة |
| `اكسيلا_أساس_رو_اس_صف` | `acsylla.base.Row.as_tuple` | دالة |
| `اكسيلا_أساس_رو_اس_قائمة` | `acsylla.base.Row.as_list` | دالة |
| `اكسيلا_أساس_رو_اس_قاموس` | `acsylla.base.Row.as_dict` | دالة |
| `اكسيلا_أساس_رو_اس_ناميد_صف` | `acsylla.base.Row.as_named_tuple` | دالة |
| `اكسيلا_أساس_رو_كولومن_عدد` | `acsylla.base.Row.column_count` | دالة |
| `اكسيلا_أساس_رو_كولومن_قيمة` | `acsylla.base.Row.column_value` | دالة |
| `اكسيلا_أساس_رو_كولومن_قيمة_حسب_فهرس` | `acsylla.base.Row.column_value_by_index` | دالة |
| `اكسيلا_أساس_سبيكولاتيف_يكسيكوتيون_بوليسي` | `acsylla.base.SpeculativeExecutionPolicy` | دالة |
| `اكسيلا_أساس_سبيكولاتيف_يكسيكوتيون_ميتريكس` | `acsylla.base.SpeculativeExecutionMetrics` | دالة |
| `اكسيلا_أساس_ستاتيمينت` | `acsylla.base.Statement` | دالة |
| `اكسيلا_أساس_ستاتيمينت_أضف_مفتاح_فهرس` | `acsylla.base.Statement.add_key_index` | دالة |
| `اكسيلا_أساس_ستاتيمينت_بيند` | `acsylla.base.Statement.bind` | دالة |
| `اكسيلا_أساس_ستاتيمينت_بيند_حسب_اسم` | `acsylla.base.Statement.bind_by_name` | دالة |
| `اكسيلا_أساس_ستاتيمينت_بيند_قائمة` | `acsylla.base.Statement.bind_list` | دالة |
| `اكسيلا_أساس_ستاتيمينت_بيند_قاموس` | `acsylla.base.Statement.bind_dict` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ريسيت_باراميتيرس` | `acsylla.base.Statement.reset_parameters` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_إعادة_محاولة_بوليسي` | `acsylla.base.Statement.set_retry_policy` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_باج_حالة` | `acsylla.base.Statement.set_page_state` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_باج_حجم` | `acsylla.base.Statement.set_page_size` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_تراسينج` | `acsylla.base.Statement.set_tracing` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_تيميستامب` | `acsylla.base.Statement.set_timestamp` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_سيريال_كونسيستينسي` | `acsylla.base.Statement.set_serial_consistency` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_كونسيستينسي` | `acsylla.base.Statement.set_consistency` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_مهلة` | `acsylla.base.Statement.set_timeout` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_هل_يديمبوتينت` | `acsylla.base.Statement.set_is_idempotent` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_هوست` | `acsylla.base.Statement.set_host` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_يكسيكوت_اس` | `acsylla.base.Statement.set_execute_as` | دالة |
| `اكسيلا_أساس_ستاتيمينت_ضبط_يكسيكوتيون_بروفيل` | `acsylla.base.Statement.set_execution_profile` | دالة |
| `اكسيلا_أساس_ستاتيمينت_يكسيكوت` | `acsylla.base.Statement.execute` | دالة |
| `اكسيلا_أساس_سجل_ميساج` | `acsylla.base.LogMessage` | دالة |
| `اكسيلا_أساس_سيسيون` | `acsylla.base.Session` | دالة |
| `اكسيلا_أساس_سيسيون_أغلق` | `acsylla.base.Session.close` | دالة |
| `اكسيلا_أساس_سيسيون_إنشاء_بريباريد` | `acsylla.base.Session.create_prepared` | دالة |
| `اكسيلا_أساس_سيسيون_بريباريد_كويري` | `acsylla.base.Session.prepared_query` | دالة |
| `اكسيلا_أساس_سيسيون_جلب_كلينت_يد` | `acsylla.base.Session.get_client_id` | دالة |
| `اكسيلا_أساس_سيسيون_جلب_ميتاداتا` | `acsylla.base.Session.get_metadata` | دالة |
| `اكسيلا_أساس_سيسيون_سبيكولاتيف_يكسيكوتيون_ميتريكس` | `acsylla.base.Session.speculative_execution_metrics` | دالة |
| `اكسيلا_أساس_سيسيون_ضبط_كيسباك` | `acsylla.base.Session.set_keyspace` | دالة |
| `اكسيلا_أساس_سيسيون_كويري` | `acsylla.base.Session.query` | دالة |
| `اكسيلا_أساس_سيسيون_ميتريكس` | `acsylla.base.Session.metrics` | دالة |
| `اكسيلا_أساس_سيسيون_ميتريكس_2` | `acsylla.base.SessionMetrics` | دالة |
| `اكسيلا_أساس_سيسيون_وس_كيسباك` | `acsylla.base.Session.use_keyspace` | دالة |
| `اكسيلا_أساس_سيسيون_يكسيكوت` | `acsylla.base.Session.execute` | دالة |
| `اكسيلا_أساس_سيسيون_يكسيكوت_باتش` | `acsylla.base.Session.execute_batch` | دالة |
| `اكسيلا_أساس_فهرس_ميتا` | `acsylla.base.IndexMeta` | دالة |
| `اكسيلا_أساس_فهرس_ميتا_اس_كقل_كويري` | `acsylla.base.IndexMeta.as_cql_query` | دالة |
| `اكسيلا_أساس_فونكتيون_ميتا` | `acsylla.base.FunctionMeta` | دالة |
| `اكسيلا_أساس_فونكتيون_ميتا_اس_كقل_كويري` | `acsylla.base.FunctionMeta.as_cql_query` | دالة |
| `اكسيلا_أساس_قيمة_نوع` | `acsylla.base.ValueType` | دالة |
| `اكسيلا_أساس_كلوستير` | `acsylla.base.Cluster` | دالة |
| `اكسيلا_أساس_كلوستير_إنشاء_سيسيون` | `acsylla.base.Cluster.create_session` | دالة |
| `اكسيلا_أساس_كلوستير_إنشاء_يكسيكوتيون_بروفيل` | `acsylla.base.Cluster.create_execution_profile` | دالة |
| `اكسيلا_أساس_كلوستير_جلب_لوجير` | `acsylla.base.Cluster.get_logger` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_أسّي_ريكونيكت` | `acsylla.base.Cluster.set_exponential_reconnect` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_أقصى_ريوسابل_اكتب_وبجيكتس` | `acsylla.base.Cluster.set_max_reusable_write_objects` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_أقصى_ستشيما_انتظار_وقت` | `acsylla.base.Cluster.set_max_schema_wait_time` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_إعادة_محاولة_بوليسي` | `acsylla.base.Cluster.set_retry_policy` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_ابليكاتيون_اسم` | `acsylla.base.Cluster.set_application_name` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_ابليكاتيون_فيرسيون` | `acsylla.base.Cluster.set_application_version` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_بروتوكول_فيرسيون` | `acsylla.base.Cluster.set_protocol_version` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_بريبار_عند_كل_هوستس` | `acsylla.base.Cluster.set_prepare_on_all_hosts` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_بلاكليست_دك` | `acsylla.base.Cluster.set_blacklist_dc` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_بلاكليست_هوستس` | `acsylla.base.Cluster.set_blacklist_hosts` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_بورت` | `acsylla.base.Cluster.set_port` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_تراسينج_أقصى_انتظار_وقت` | `acsylla.base.Cluster.set_tracing_max_wait_time` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_تراسينج_إعادة_محاولة_انتظار_وقت` | `acsylla.base.Cluster.set_tracing_retry_wait_time` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_تراسينج_كونسيستينسي` | `acsylla.base.Cluster.set_tracing_consistency` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_تسجيل_رد_نداء` | `acsylla.base.Cluster.set_logging_callback` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_تكب_كيباليف` | `acsylla.base.Cluster.set_tcp_keepalive` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_تكب_نوديلي` | `acsylla.base.Cluster.set_tcp_nodelay` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_توكين_اوار_راوتينج` | `acsylla.base.Cluster.set_token_aware_routing` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_توكين_اوار_راوتينج_شوفل_ريبليكاس` | `acsylla.base.Cluster.set_token_aware_routing_shuffle_replicas` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_تيميستامب_جين` | `acsylla.base.Cluster.set_timestamp_gen` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_جديد_ريكويست_راتيو` | `acsylla.base.Cluster.set_new_request_ratio` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_حمّل_بالانك_دك_اوار` | `acsylla.base.Cluster.set_load_balance_dc_aware` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_حمّل_بالانك_راك_اوار` | `acsylla.base.Cluster.set_load_balance_rack_aware` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_حمّل_بالانك_راوند_روبين` | `acsylla.base.Cluster.set_load_balance_round_robin` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_دس_بلينتيكست_اوثينتيكاتور` | `acsylla.base.Cluster.set_dse_plaintext_authenticator` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_دس_بلينتيكست_اوثينتيكاتور_بروكسي` | `acsylla.base.Cluster.set_dse_plaintext_authenticator_proxy` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_دس_جسابي_اوثينتيكاتور` | `acsylla.base.Cluster.set_dse_gssapi_authenticator` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_دس_جسابي_اوثينتيكاتور_بروكسي` | `acsylla.base.Cluster.set_dse_gssapi_authenticator_proxy` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_راندوميزيد_كونتاكت_بوينتس` | `acsylla.base.Cluster.set_randomized_contact_points` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_ريسولف_مهلة` | `acsylla.base.Cluster.set_resolve_timeout` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_ريكويست_مهلة` | `acsylla.base.Cluster.set_request_timeout` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_سبيكولاتيف_يكسيكوتيون_بوليسي` | `acsylla.base.Cluster.set_speculative_execution_policy` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_سجل_ليفيل` | `acsylla.base.Cluster.set_log_level` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_سل` | `acsylla.base.Cluster.set_ssl` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_سيريال_كونسيستينسي` | `acsylla.base.Cluster.set_serial_consistency` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كريدينتيالس` | `acsylla.base.Cluster.set_credentials` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كلاود_سيكور_كونيكتيون_بوندل` | `acsylla.base.Cluster.set_cloud_secure_connection_bundle` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كلينت_يد` | `acsylla.base.Cluster.set_client_id` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كور_كونيكتيونس_بير_هوست` | `acsylla.base.Cluster.set_core_connections_per_host` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كوليسك_تأخير` | `acsylla.base.Cluster.set_coalesce_delay` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كونتاكت_بوينتس` | `acsylla.base.Cluster.set_contact_points` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كونستانت_ريكونيكت` | `acsylla.base.Cluster.set_constant_reconnect` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كونسيستينسي` | `acsylla.base.Cluster.set_consistency` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كونيكت_مهلة` | `acsylla.base.Cluster.set_connect_timeout` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_كويوي_حجم_يو` | `acsylla.base.Cluster.set_queue_size_io` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_لاتينسي_اوار_راوتينج` | `acsylla.base.Cluster.set_latency_aware_routing` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_لاتينسي_اوار_راوتينج_سيتينجس` | `acsylla.base.Cluster.set_latency_aware_routing_settings` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_لوكال_ادريس` | `acsylla.base.Cluster.set_local_address` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_لوكال_بورت_مدى` | `acsylla.base.Cluster.set_local_port_range` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_مونيتور_ريبورتينج_ينتيرفال` | `acsylla.base.Cluster.set_monitor_reporting_interval` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_نو_سبيكولاتيف_يكسيكوتيون_بوليسي` | `acsylla.base.Cluster.set_no_speculative_execution_policy` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_نو_كومباكت` | `acsylla.base.Cluster.set_no_compact` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_نوم_ثريدس_يو` | `acsylla.base.Cluster.set_num_threads_io` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_هوست_ليستينير_رد_نداء` | `acsylla.base.Cluster.set_host_listener_callback` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_هوستنام_ريسولوتيون` | `acsylla.base.Cluster.set_hostname_resolution` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_هيرتبيت_ينتيرفال` | `acsylla.base.Cluster.set_heartbeat_interval` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_وس_بيتا_بروتوكول_فيرسيون` | `acsylla.base.Cluster.set_use_beta_protocol_version` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_وس_ستشيما` | `acsylla.base.Cluster.set_use_schema` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_وهيتيليست_دك` | `acsylla.base.Cluster.set_whitelist_dc` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_وهيتيليست_هوستس` | `acsylla.base.Cluster.set_whitelist_hosts` | دالة |
| `اكسيلا_أساس_كلوستير_ضبط_يدل_مهلة` | `acsylla.base.Cluster.set_idle_timeout` | دالة |
| `اكسيلا_أساس_كولومن_ميتا` | `acsylla.base.ColumnMeta` | دالة |
| `اكسيلا_أساس_كونسيستينسي` | `acsylla.base.Consistency` | دالة |
| `اكسيلا_أساس_كيسباك_ميتا` | `acsylla.base.KeyspaceMeta` | دالة |
| `اكسيلا_أساس_كيسباك_ميتا_اس_كقل_كويري` | `acsylla.base.KeyspaceMeta.as_cql_query` | دالة |
| `اكسيلا_أساس_لاتينسي_اوار_راوتينج_سيتينجس` | `acsylla.base.LatencyAwareRoutingSettings` | دالة |
| `اكسيلا_أساس_لوجير` | `acsylla.base.Logger` | دالة |
| `اكسيلا_أساس_لوجير_جلب_لوجير` | `acsylla.base.Logger.get_logger` | دالة |
| `اكسيلا_أساس_لوجير_ضبط_تسجيل_رد_نداء` | `acsylla.base.Logger.set_logging_callback` | دالة |
| `اكسيلا_أساس_لوجير_ضبط_سجل_ليفيل` | `acsylla.base.Logger.set_log_level` | دالة |
| `اكسيلا_أساس_ماتيرياليزيد_عرض_ميتا` | `acsylla.base.MaterializedViewMeta` | دالة |
| `اكسيلا_أساس_ماتيرياليزيد_عرض_ميتا_اس_كقل_كويري` | `acsylla.base.MaterializedViewMeta.as_cql_query` | دالة |
| `اكسيلا_أساس_ميتاداتا` | `acsylla.base.Metadata` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_اجريجات_ميتا` | `acsylla.base.Metadata.get_aggregate_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_اجريجاتيس` | `acsylla.base.Metadata.get_aggregates` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_اجريجاتيس_ميتا` | `acsylla.base.Metadata.get_aggregates_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_تابل_ميتا` | `acsylla.base.Metadata.get_table_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_تابليس` | `acsylla.base.Metadata.get_tables` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_تابليس_ميتا` | `acsylla.base.Metadata.get_tables_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_سنابشوت_فيرسيون` | `acsylla.base.Metadata.get_snapshot_version` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_فهرس_ميتا` | `acsylla.base.Metadata.get_index_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_فونكتيون_ميتا` | `acsylla.base.Metadata.get_function_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_فونكتيونس` | `acsylla.base.Metadata.get_functions` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_فونكتيونس_ميتا` | `acsylla.base.Metadata.get_functions_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_فيرسيون` | `acsylla.base.Metadata.get_version` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_كيسباسيس` | `acsylla.base.Metadata.get_keyspaces` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_كيسباك_ميتا` | `acsylla.base.Metadata.get_keyspace_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_ماتيرياليزيد_عرض_ميتا` | `acsylla.base.Metadata.get_materialized_view_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_ماتيرياليزيد_عروض` | `acsylla.base.Metadata.get_materialized_views` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_ماتيرياليزيد_عروض_ميتا` | `acsylla.base.Metadata.get_materialized_views_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_وسير_أنواع` | `acsylla.base.Metadata.get_user_types` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_وسير_أنواع_ميتا` | `acsylla.base.Metadata.get_user_types_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_وسير_نوع_ميتا` | `acsylla.base.Metadata.get_user_type_meta` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_ينديكسيس` | `acsylla.base.Metadata.get_indexes` | دالة |
| `اكسيلا_أساس_ميتاداتا_جلب_ينديكسيس_ميتا` | `acsylla.base.Metadata.get_indexes_meta` | دالة |
| `اكسيلا_أساس_نتيجة` | `acsylla.base.Result` | دالة |
| `اكسيلا_أساس_نتيجة_أول` | `acsylla.base.Result.first` | دالة |
| `اكسيلا_أساس_نتيجة_باج_حالة` | `acsylla.base.Result.page_state` | دالة |
| `اكسيلا_أساس_نتيجة_عدد` | `acsylla.base.Result.count` | دالة |
| `اكسيلا_أساس_نتيجة_كل` | `acsylla.base.Result.all` | دالة |
| `اكسيلا_أساس_نتيجة_كولومن_عدد` | `acsylla.base.Result.column_count` | دالة |
| `اكسيلا_أساس_نتيجة_كولومنس_ناميس` | `acsylla.base.Result.columns_names` | دالة |
| `اكسيلا_أساس_نتيجة_يملك_مور_باجيس` | `acsylla.base.Result.has_more_pages` | دالة |
| `اكسيلا_أساس_نيستيد_نوع_ميتا` | `acsylla.base.NestedTypeMeta` | دالة |
| `اكسيلا_أساس_هوست_ليستينير_يفينت` | `acsylla.base.HostListenerEvent` | دالة |
| `اكسيلا_أساس_وسير_نوع_فيلد_ميتا` | `acsylla.base.UserTypeFieldMeta` | دالة |
| `اكسيلا_أساس_وسير_نوع_ميتا` | `acsylla.base.UserTypeMeta` | دالة |
| `اكسيلا_أساس_وسير_نوع_ميتا_اس_كقل_كويري` | `acsylla.base.UserTypeMeta.as_cql_query` | دالة |
| `اكسيلا_فاكتوريس_إنشاء_باتش_كاونتير` | `acsylla.factories.create_batch_counter` | دالة |
| `اكسيلا_فاكتوريس_إنشاء_باتش_لوجيد` | `acsylla.factories.create_batch_logged` | دالة |
| `اكسيلا_فاكتوريس_إنشاء_باتش_ونلوجيد` | `acsylla.factories.create_batch_unlogged` | دالة |
| `اكسيلا_فاكتوريس_إنشاء_ستاتيمينت` | `acsylla.factories.create_statement` | دالة |
| `اكسيلا_فاكتوريس_إنشاء_كلوستير` | `acsylla.factories.create_cluster` | دالة |
| `اكسيلا_فاكتوريس_جلب_لوجير` | `acsylla.factories.get_logger` | دالة |
