# frozen_string_literal: true

require "bundler/gem_tasks"
require "rake/testtask"

begin
  require "rake/extensiontask"

  PLATFORMS = [
    "aarch64-linux-gnu",
    "aarch64-linux-musl",
    "arm64-darwin",
    "x86_64-darwin",
    "x86_64-linux-gnu",
    "x86_64-linux-musl"
  ].freeze

  RUST_TARGETS = {
    "aarch64-linux-gnu" => "aarch64-unknown-linux-gnu",
    "aarch64-linux-musl" => "aarch64-unknown-linux-musl",
    "arm64-darwin" => "aarch64-apple-darwin",
    "x86_64-darwin" => "x86_64-apple-darwin",
    "x86_64-linux-gnu" => "x86_64-unknown-linux-gnu",
    "x86_64-linux-musl" => "x86_64-unknown-linux-musl",
  }.freeze

  CROSS_TOOLCHAINS = {
    "aarch64-linux-gnu" => "aarch64-linux-gnu",
    "aarch64-linux-musl" => "aarch64-linux-musl",
    "arm64-darwin" => "aarch64-apple-darwin",
    "x86_64-darwin" => "x86_64-apple-darwin",
    "x86_64-linux-gnu" => "x86_64-linux-gnu",
    "x86_64-linux-musl" => "x86_64-unknown-linux-musl",
  }.freeze

  RCD_NATIVE_RUBY = "4.1.0"

  RUST_TOOLCHAIN = File.read(File.expand_path("rust/rust-toolchain.toml", __dir__))[/^channel = "(.+)"$/, 1]

  Rake::ExtensionTask.new do |ext|
    ext.name = "tsrs"
    ext.source_pattern = "*.{c,h}"
    ext.ext_dir = "ext/tsrs"
    ext.lib_dir = "lib/tsrs"
    ext.gem_spec = Gem::Specification.load("tsrs.gemspec")
    ext.cross_compile = true
    ext.cross_platform = PLATFORMS
  end

  desc "Build the Rust library for the native platform"
  task :cargo do
    Dir.chdir("rust") { sh "cargo build --release --locked" }

    FileUtils.rm_f(Dir.glob("tmp/*/tsrs/*/tsrs.{bundle,so}"))
  end

  Rake::Task["compile"].prerequisites.unshift("cargo")

  namespace "gem" do
    task "prepare" do
      require "rake_compiler_dock"

      sh "bundle config set cache_all true"

      gemspec_path = File.expand_path("./tsrs.gemspec", __dir__)
      spec = eval(File.read(gemspec_path), binding, gemspec_path) # rubocop:disable Security/Eval

      RakeCompilerDock.set_ruby_cc_version(spec.required_ruby_version.as_list)
    rescue LoadError
      abort "rake_compiler_dock is required for this task"
    end

    PLATFORMS.each do |platform|
      desc "Build all native binary gems in parallel"
      multitask "native" => platform

      desc "Build the native gem for #{platform}"
      task platform => "prepare" do
        rust_target = RUST_TARGETS.fetch(platform)
        toolchain = CROSS_TOOLCHAINS.fetch(platform)
        cc, cxx = platform.end_with?("darwin") ? ["clang", "clang++"] : ["gcc", "g++"]
        target_env = rust_target.tr("-", "_")

        cross_env = [
          "CC_#{target_env}=#{toolchain}-#{cc}",
          "CXX_#{target_env}=#{toolchain}-#{cxx}",
          "AR_#{target_env}=#{toolchain}-ar",
          "CARGO_TARGET_#{target_env.upcase}_LINKER=#{toolchain}-#{cc}"
        ]

        cross_env << "CARGO_TARGET_#{target_env.upcase}_RUSTFLAGS='-C target-feature=-crt-static'" if rust_target.end_with?("-musl")

        # extconf.rb runs cargo outside rust/, so the pinned toolchain has to be the default one.
        RakeCompilerDock.sh(
          "set -e; " \
          "curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | " \
          "sh -s -- -y --no-modify-path --profile minimal --default-toolchain #{RUST_TOOLCHAIN} --target #{rust_target}; " \
          ". \"$HOME/.cargo/env\"; " \
          "export #{cross_env.join(" ")}; " \
          "(cd rust && cargo build --release --locked --target #{rust_target}); " \
          "export RCD_PLATFORM=#{platform}; " \
          "rake native:#{platform} gem RUBY_CC_VERSION='#{ENV.fetch("RUBY_CC_VERSION", nil)}'",
          platform: platform,
          ruby: RCD_NATIVE_RUBY
        )
      end
    end
  end
rescue LoadError => e
  warn "WARNING: Failed to load extension tasks: #{e.message}"

  desc "Compile task not available (rake-compiler not installed)"
  task :compile do
    abort "rake-compiler is required: #{e.message}\n\nRun: bundle install"
  end
end

Rake::TestTask.new(:test) do |t|
  t.libs << "test"
  t.libs << "lib"
  t.test_files = FileList["test/**/*_test.rb"]
end

begin
  require "rubocop/rake_task"

  RuboCop::RakeTask.new
rescue LoadError => e
  desc "RuboCop task not available (rubocop not installed)"
  task :rubocop do
    abort "rubocop is required: #{e.message}\n\nRun: bundle install"
  end
end

desc "Generate RBS signatures from the inline annotations"
task :rbs do
  sh "bundle exec rbs-inline --opt-out --output=sig/ lib/"
end

desc "Type check with Steep"
task :steep do
  sh "bundle exec steep check"
end

task test: :compile
task default: [:test, :rubocop, :steep]
