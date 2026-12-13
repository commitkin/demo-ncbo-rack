# NCBO ontology upload replay

Run `bundle install` and `bundle exec rake test` on Ruby 3.4.8, x86-64 Linux. This uses the locked Rack 3.2.9 release. The test builds an in-memory file upload with Faraday, then parses it locally with Rack. It makes no API call.

- `lib/` and the license come from ncbo/ontologies_api_ruby_client at `2f5ef1b852286b7ee0acc615fb49874d700a325c` (2.9.2).
- NCBO added [test/test_http.rb](https://github.com/ncbo/ontologies_api_ruby_client/blob/39d144e34f8f6f742c5f7da6ecd3f2e76b7efb53/test/test_http.rb) with its [fix](https://github.com/ncbo/ontologies_api_ruby_client/pull/62). We copied it unchanged onto the earlier client. The demo Rake task selects only the multipart test, reports file hashes and removes the per-run gem directory prefix from printed stack frames for comparison.
- The focused Gemfile and lock retain the runtime gems, Minitest and Rake from [the fix’s lock](https://github.com/ncbo/ontologies_api_ruby_client/blob/39d144e34f8f6f742c5f7da6ecd3f2e76b7efb53/Gemfile.lock) with their versions and checksums. We load the client from source, omit unrelated development tools, use Bundler 2.6.9 and allow Rack ~> 3.2.8 because both producer snapshots identify as 3.2.8. Commitkin substitutes each packaged snapshot for the locked release.
- To try the fix, apply `git apply demo/quote.patch` and rerun the same test. The patch is the complete change to `lib/` in NCBO commit `39d144e34f8f6f742c5f7da6ecd3f2e76b7efb53`. It quotes the media type in the client’s header. Rack validation stays intact.
