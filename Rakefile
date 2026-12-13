require "digest"

task :test do
  ARGV.replace(%w[--name test_multipart_upload_can_be_parsed_by_rack --seed 62])
  require_relative "test/test_http"

  rack = Gem.loaded_specs.fetch("rack")
  # Keep all frames, but omit the random installation directory from printed paths.
  prefix = File.dirname(rack.full_gem_path) + "/"
  filter = Minitest.backtrace_filter
  paths = Object.new
  paths.define_singleton_method(:filter) do |trace|
    filter.filter(trace).map { |line| line.is_a?(String) ? line.delete_prefix(prefix) : line }
  end
  Minitest.backtrace_filter = paths

  parser = $LOADED_FEATURES.find { |path| path.end_with?("/rack/multipart/parser.rb") }
  abort "Unexpected parser" unless File.identical?(parser, File.join(rack.full_gem_path, "lib/rack/multipart/parser.rb"))
  puts RUBY_DESCRIPTION
  puts "#{rack.full_name} loaded from #{parser}"
  puts "parser sha256=#{Digest::SHA256.file(parser)}"
  puts "client sha256=#{Digest::SHA256.file("lib/ontologies_api_client/http.rb")}"
  puts "test sha256=#{Digest::SHA256.file("test/test_http.rb")}"
  puts "lock sha256=#{Digest::SHA256.file("Gemfile.lock")}"
end
