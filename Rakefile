require "bundler/gem_tasks"
require "minitest/test_task"

Minitest::TestTask.create(:test)

namespace :test do
  desc "Run tests on Ruby file changes"
  task :watch do
    sh "fd .*.rb | entr -d rake test"
  end
end

task :default => :test
