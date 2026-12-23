# Rails Integration

RobotLab integrates seamlessly with Ruby on Rails applications.

## Installation

### Gemfile

```ruby
gem "robot_lab-rails"

# The examples in this guide use the Claude Code agent as the model. Its
# provider registers itself as :claude_code when required.
gem "ruby_llm-providers-claude_code", require: "ruby_llm/providers/claude_code"

# Optional: local models served by LM Studio (registers the :lms provider,
# defaults to http://localhost:1234/v1, no API key needed).
gem "ruby_llm-providers-lms", require: "ruby_llm/providers/lms"
```

The `claude_code` provider runs the Claude Code CLI (`claude`), which must be on your `PATH` and logged in. To use a hosted API instead, skip that gem and set a provider such as `anthropic` with its API key.

With the LM Studio gem loaded, a robot can run on a local model by naming the provider when it is built:

```ruby
RobotLab.build(
  name: "local_bot",
  provider: :lms,
  model: "qwen4-35b-a3b-mlx",
  system_prompt: "You are a helpful assistant."
)
```

### Generate Files

```bash
rails generate robot_lab:install
```

This creates:

```
config/initializers/robot_lab.rb  # Logger setup
db/migrate/*_create_robot_lab_tables.rb  # Database tables
app/models/robot_lab_thread.rb  # Thread model
app/models/robot_lab_result.rb  # Result model
app/jobs/robot_run_job.rb  # Background job for robot execution
app/robots/  # Directory for robots
app/tools/   # Directory for tools
```

Options:

- `--skip-migration` — Skip database migration generation
- `--skip-job` — Skip background job generation

### Run Migrations

```bash
rails db:migrate
```

## Configuration

RobotLab uses [MywayConfig](https://github.com/madbomber/myway_config) for static configuration. Settings are loaded from YAML files and environment variables in the following priority order:

1. **Bundled defaults** (`lib/robot_lab/config/defaults.yml`)
2. **Environment-specific overrides** (development, test, production sections)
3. **XDG user config** (`~/.config/robot_lab/robot_lab.yml`)
4. **Project config** (`./config/robot_lab.yml`)
5. **Environment variables** (`ROBOT_LAB_*` prefix)

### Project Config File

In a Rails app `config/robot_lab.yml` is keyed by Rails environment, and only the section matching `Rails.env` is read. A top-level `defaults:` section is ignored here (it exists only in the gem's bundled `defaults.yml`), so share common settings with a YAML anchor. The file is run through ERB. Write values as plain strings (`log_level: debug`); YAML symbols such as `:debug` are rejected when the app boots.

```yaml title="config/robot_lab.yml"
ruby_llm_shared: &ruby_llm
  anthropic_api_key: <%= ENV['ANTHROPIC_API_KEY'] %>
  openai_api_key: <%= ENV['OPENAI_API_KEY'] %>
  provider: claude_code
  model: sonnet-5.5
  request_timeout: 180

development:
  # Template path auto-detected as app/prompts in Rails
  # template_path: app/prompts
  ruby_llm:
    <<: *ruby_llm
    log_level: debug

test:
  streaming_enabled: false
  ruby_llm:
    model: claude-haiku-4-5
    request_timeout: 30

production:
  ruby_llm:
    <<: *ruby_llm
    max_retries: 5
```

The configured `model` is used by every robot that is built without a `model:` of its own. Likewise, the configured `provider` is used by every robot built without a `provider:` (robot_lab 0.6.2 and later). Precedence is the `RobotLab.build` argument, then the template's front matter, then this configuration. When none of them names a provider, RubyLLM infers it from the model.

### Environment Variables

Environment variables use the `ROBOT_LAB_` prefix with double underscores for nested keys:

```bash
ROBOT_LAB_RUBY_LLM__ANTHROPIC_API_KEY=sk-ant-...
ROBOT_LAB_RUBY_LLM__PROVIDER=claude_code
ROBOT_LAB_RUBY_LLM__MODEL=sonnet-5.5
ROBOT_LAB_RUBY_LLM__REQUEST_TIMEOUT=180
```

RobotLab also falls back to standard provider environment variables (e.g. `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`) when the prefixed versions are not set.

### Initializer

The generated initializer wires the logger to `Rails.logger` (below a comment block that summarizes the configuration sources above):

```ruby title="config/initializers/robot_lab.rb"
# frozen_string_literal: true

# Set the RobotLab logger to use Rails.logger
RobotLab.config.logger = Rails.logger
```

`RobotLab.configure` yields the same config object if you prefer a block for runtime attributes:

```ruby
RobotLab.configure do |c|
  c.logger = Rails.logger
end
```

### Accessing Configuration

```ruby
# Read configuration values
RobotLab.config.ruby_llm.provider          #=> "claude_code"
RobotLab.config.ruby_llm.model             #=> "sonnet-5.5"
RobotLab.config.ruby_llm.anthropic_api_key #=> "sk-ant-..."
RobotLab.config.ruby_llm.request_timeout   #=> 180
RobotLab.config.streaming_enabled          #=> true
```

## Creating Robots

### Robot Generator

```bash
rails generate robot_lab:robot Support
rails generate robot_lab:robot Billing --description="Handles billing inquiries"
rails generate robot_lab:robot Router --routing
rails generate robot_lab:robot Support --tools=order_lookup,refund_processor
```

Options:

- `--description` — Robot description (defaults to `"A helpful <Name> robot"`)
- `--routing` — Generate a routing robot (subclasses `RobotLab::Robot`, overrides `call`) instead of the plain factory-style robot
- `--tools` — List of tool names; emitted as commented-out entries in the generated `tools` array for you to uncomment and wire up

### Robot Class

Robots are plain Ruby classes with a `.build` factory method that calls `RobotLab.build` with keyword arguments:

```ruby title="app/robots/support_robot.rb"
# frozen_string_literal: true

class SupportRobot
  def self.build(**options)
    RobotLab.build(
      name: "support",
      description: "Handles customer support inquiries",
      system_prompt: "You are a helpful support assistant.",
      provider: :claude_code,
      model: "sonnet-5.5",
      local_tools: [OrderLookup],
      **options
    )
  end
end
```

### Routing Robot Class

A routing robot classifies requests and activates optional tasks in a Network. It subclasses `RobotLab::Robot` and overrides `call(result)`:

```ruby title="app/robots/classifier_robot.rb"
# frozen_string_literal: true

class ClassifierRobot < RobotLab::Robot
  SYSTEM_PROMPT = <<~PROMPT
    You are a routing robot that classifies user requests.

    Analyze the user's request and respond with ONLY the category name.
    Valid categories: billing, technical, general
  PROMPT

  def self.build(**options)
    new(
      name: "classifier",
      description: "Classifies support requests",
      system_prompt: SYSTEM_PROMPT,
      **options
    )
  end

  def call(result)
    context = extract_run_context(result)
    message = context.delete(:message)

    robot_result = run(message, **context)

    new_result = result
      .with_context(@name.to_sym, robot_result)
      .continue(robot_result)

    category = robot_result.last_text_content.to_s.strip.downcase

    case category
    when /billing/  then new_result.activate(:billing)
    when /technical/ then new_result.activate(:technical)
    else new_result.activate(:general)
    end
  end
end
```

Use the routing robot as the first task in a network:

```ruby
classifier = ClassifierRobot.build
billing    = BillingRobot.build
technical  = TechnicalRobot.build

network = RobotLab.create_network(name: "support") do
  task :classifier, classifier, depends_on: :none
  task :billing,    billing,    depends_on: :optional
  task :technical,  technical,  depends_on: :optional
end

result = network.run(message: "I was charged twice")
```

### Custom Tool

Tools subclass `RobotLab::Tool` (which extends `RubyLLM::Tool`):

```ruby title="app/tools/order_lookup.rb"
# frozen_string_literal: true

class OrderLookup < RobotLab::Tool
  description "Look up an order by ID"
  parameter :order_id, type: "string", description: "The order ID to look up"

  def execute(order_id:)
    order = Order.find_by(id: order_id)
    return "Order not found" unless order

    {
      id: order.id,
      status: order.status,
      total: order.total.to_s,
      created_at: order.created_at.iso8601
    }.to_json
  end
end
```

### Using in Controllers

```ruby title="app/controllers/chat_controller.rb"
class ChatController < ApplicationController
  def create
    robot = SupportRobot.build
    result = robot.run(params[:message])

    render json: {
      response: result.last_text_content,
      robot_name: result.robot_name
    }
  end
end
```

### Using a Network in Controllers

Networks use `RobotLab.create_network` with a block DSL that defines tasks. Each task wraps a robot with dependency declarations:

```ruby title="app/controllers/chat_controller.rb"
class ChatController < ApplicationController
  def create
    support_robot  = SupportRobot.build
    billing_robot  = BillingRobot.build

    network = RobotLab.create_network(name: "customer_service") do
      task :support, support_robot, depends_on: :none
      task :billing, billing_robot, depends_on: :optional
    end

    result = network.run(message: params[:message], user_id: current_user.id)

    # result is a SimpleFlow::Result
    # result.value is a RobotResult from the last robot
    render json: {
      response: result.value.last_text_content,
      robot_name: result.value.robot_name
    }
  end
end
```

## Prompt Templates

### Template Location

Templates are `.md` files with YAML front matter, stored in `app/prompts/` (auto-configured for Rails):

```
app/prompts/
├── support.md
├── billing.md
└── router.md
```

### Template Format

```markdown title="app/prompts/support.md"
---
description: Customer support assistant
parameters:
  company_name: null
  tone: friendly
model: sonnet-5.5
temperature: 0.7
---
You are a support agent for <%= company_name %>.
Respond in a <%= tone %> manner.

Your responsibilities:
- Answer product questions
- Help with order issues
- Provide friendly assistance
```

### Template Usage

```ruby
# Pass context to fill template parameters
# The provider cannot be set in front matter, so name it here.
robot = RobotLab.build(
  name: "support",
  template: :support,
  provider: :claude_code,
  context: { company_name: "Acme Corp" }
)

# Parameters with defaults (like `tone: friendly`) are optional.
# Parameters set to null are required and must be provided via context.
result = robot.run("I need help with my order")
```

## Action Cable Integration

### Channel

```ruby title="app/channels/chat_channel.rb"
class ChatChannel < ApplicationCable::Channel
  def subscribed
    stream_from "chat_#{params[:session_id]}"
  end

  def receive(data)
    message    = data["message"]
    session_id = data["session_id"]

    robot  = SupportRobot.build
    result = robot.run(message)

    ActionCable.server.broadcast(
      "chat_#{session_id}",
      {
        event: "complete",
        response: result.last_text_content,
        robot_name: result.robot_name
      }
    )
  end
end
```

### JavaScript Client

```javascript
const channel = consumer.subscriptions.create(
  { channel: "ChatChannel", session_id: sessionId },
  {
    received(data) {
      if (data.event === "complete") {
        displayMessage(data.response);
      }
    }
  }
);

channel.send({ message: "Hello!", session_id: sessionId });
```

## Background Jobs

### RobotLab::Job Base Class

All RobotLab background jobs inherit from `RobotLab::Job` (`RobotLab::RailsIntegration::Job`), which handles the full robot-run lifecycle automatically:

1. Resolves the robot class (from the `robot_class` DSL or a `robot_class:` kwarg at enqueue time)
2. Finds or creates a `RobotLabThread` record and stamps the incoming message
3. Wires Turbo Stream callbacks when `turbo-rails` is available (graceful no-op otherwise)
4. Runs the robot with the tools it was built with (`tools: :inherit`; pass `tools: :none` or a list at enqueue time to change that) and persists the `RobotResult` to `RobotLabResult`
5. Broadcasts a completion or error event via Turbo Streams

`retry_on StandardError` (3 attempts, 5 s wait) and `discard_on ActiveJob::DeserializationError` are configured by default.

### RobotRunJob (Generated)

The install generator creates a thin subclass you can enqueue with any robot class at runtime:

```ruby title="app/jobs/robot_run_job.rb"
class RobotRunJob < RobotLab::Job
  queue_as :default
end
```

```ruby
# Enqueue from a controller — pass robot_class: as a string
RobotRunJob.perform_later(
  robot_class: "SupportRobot",
  message:     params[:message],
  thread_id:   session_id
)

render json: { status: "processing" }
```

### Dedicated Job (robot_class DSL)

Generate a job pre-bound to a specific robot class so callers never need to pass `robot_class:`:

```bash
rails generate robot_lab:job Support            # binds to SupportRobot, queue: default
rails generate robot_lab:job Support --queue ai # custom queue name
```

```ruby title="app/jobs/support_job.rb"
class SupportJob < RobotLab::Job
  queue_as :default
  robot_class SupportRobot
end
```

```ruby
# No robot_class: needed at enqueue time
SupportJob.perform_later(message: params[:message], thread_id: session_id)
```

The `robot_class` DSL is per-subclass and does not affect sibling job classes.

### Omitting thread_id (fire-and-forget)

When `thread_id` is omitted the job runs the robot and returns the result without any persistence or broadcasting:

```ruby
RobotRunJob.perform_later(robot_class: "ChatRobot", message: "ping")
```

### Turbo Stream Token Streaming

When `turbo-rails` is installed, `RobotLab::Job` automatically streams content tokens and tool call badges to the browser in real time.

#### View Setup

Subscribe to the thread's Turbo Stream channel in your view:

```erb
<%= turbo_stream_from "robot_lab_thread_#{@thread_id}" %>

<div id="robot_response"></div>
<div id="robot_tools"></div>
<div id="robot_status">Processing...</div>
<div id="robot_errors"></div>
```

As the robot generates tokens, they are appended to `#robot_response`. Tool calls appear as badges in `#robot_tools`. On completion, `#robot_status` is replaced with "Complete".

#### TurboStreamCallbacks API

`RobotLab::RailsIntegration::TurboStreamCallbacks` is a stateless utility module for building callback Procs. Use it outside of `RobotRunJob` for custom streaming setups:

```ruby
# Check if Turbo Streams is available
RobotLab::RailsIntegration::TurboStreamCallbacks.available?

# Build a content streaming callback
on_content = RobotLab::RailsIntegration::TurboStreamCallbacks.build_content_callback(
  stream_name: "robot_lab_thread_#{thread_id}",
  target: "robot_response"  # default
)

# Build a tool call badge callback
on_tool_call = RobotLab::RailsIntegration::TurboStreamCallbacks.build_tool_call_callback(
  stream_name: "robot_lab_thread_#{thread_id}",
  target: "robot_tools"  # default
)

# Wire into a robot at build time
robot = SupportRobot.build(on_content: on_content, on_tool_call: on_tool_call)
robot.run(message)
```

The stream name convention is `"robot_lab_thread_#{thread_id}"`, matching the `RobotLabThread.session_id` pattern.

### Custom Background Job

For full control outside of the `RobotLab::Job` lifecycle (e.g. custom persistence or a different broadcasting strategy), inherit from `ApplicationJob` directly:

```ruby title="app/jobs/process_message_job.rb"
class ProcessMessageJob < ApplicationJob
  queue_as :default

  def perform(session_id:, message:, user_id:)
    robot  = SupportRobot.build
    result = robot.run(message)

    ActionCable.server.broadcast(
      "chat_#{session_id}",
      {
        event: "complete",
        response: result.last_text_content,
        robot_name: result.robot_name
      }
    )
  end
end
```

## Recurring Tasks (Solid Queue)

When using [Solid Queue](https://github.com/rails/solid_queue), you can schedule robot runs without writing a thin wrapper job. Solid Queue's `command:` key in `config/recurring.yml` calls a class method directly, eliminating unnecessary glue code.

### Orchestrator class

Keep the scheduling logic in a plain Ruby class. The class method fans out per-item jobs — or runs a robot directly:

```ruby title="app/services/daily_digest.rb"
class DailyDigest
  def self.run
    User.digest_subscribers.find_each do |user|
      DailyDigestJob.perform_later(user_id: user.id)
    end
  end
end
```

### Wiring in recurring.yml

Reference the method directly in `config/recurring.yml`:

```yaml title="config/recurring.yml"
daily_digest:
  command: "DailyDigest.run"
  schedule: "every day at 06:00"
```

No wrapper job needed. `DailyDigest.run` is a plain class method — independently testable without enqueuing anything.

### Queue configuration

Solid Queue sends recurring commands to the `solid_queue_recurring` queue by default. Add a dedicated worker in `config/queue.yml` so recurring runs don't compete with your main job queues:

```yaml title="config/queue.yml"
production:
  workers:
    - queues: [solid_queue_recurring]
      threads: 1
    - queues: [default, ai]
      threads: 3
```

Override the queue per task with `queue:` to route recurring robot runs through a shared worker:

```yaml title="config/recurring.yml"
daily_digest:
  command: "DailyDigest.run"
  schedule: "every day at 06:00"
  queue: ai
```

### Using robot_lab-to for overnight runs

The `robot_lab-to` gem's `RobotLab::To.run` is designed for a single autonomous session, making it a natural fit for a Solid Queue recurring task:

```ruby title="app/services/nightly_analysis.rb"
class NightlyAnalysis
  def self.run
    RobotLab::To.run(
      "Analyze yesterday's support tickets and generate a quality report",
      max_iterations: 10,
      stop_when: "Report is written to disk"
    )
  end
end
```

```yaml title="config/recurring.yml"
nightly_analysis:
  command: "NightlyAnalysis.run"
  schedule: "every day at 02:00"
  queue: ai
```

> `RobotLab::To.run` is synchronous. Solid Queue runs it inside a worker process — this is intentional. Each nightly run blocks its worker for the duration of the autonomous loop.

## Testing

### Test Configuration

Use `config/robot_lab.yml` to configure the test environment with a faster, cheaper model:

```yaml title="config/robot_lab.yml"
test:
  max_iterations: 3
  streaming_enabled: false
  ruby_llm:
    model: claude-haiku-4-5
    request_timeout: 30
    max_retries: 1
```

### Robot Tests

```ruby title="test/robots/support_robot_test.rb"
require "test_helper"

class SupportRobotTest < ActiveSupport::TestCase
  test "builds valid robot" do
    robot = SupportRobot.build
    assert_equal "support", robot.name
  end

  test "robot has correct model" do
    robot = SupportRobot.build
    assert_equal "sonnet-5.5", robot.model
  end

  test "robot has local tools" do
    robot = SupportRobot.build
    tool_names = robot.local_tools.map(&:name)
    assert_includes tool_names, "order_lookup"
  end
end
```

### Integration Tests

```ruby title="test/integration/chat_test.rb"
require "test_helper"

class ChatTest < ActionDispatch::IntegrationTest
  test "processes chat message" do
    VCR.use_cassette("chat_response") do
      post chat_path, params: { message: "Hello" }
      assert_response :success

      json = JSON.parse(response.body)
      assert json["response"].present?
    end
  end
end
```

## Models

### Thread Model

```ruby title="app/models/robot_lab_thread.rb"
class RobotLabThread < ApplicationRecord
  has_many :results,
           class_name: "RobotLabResult",
           foreign_key: :session_id,
           primary_key: :session_id,
           dependent: :destroy

  validates :session_id, presence: true, uniqueness: true

  def self.find_or_create_by_session_id(id)
    find_or_create_by(session_id: id)
  end

  def last_result
    results.order(sequence_number: :desc).first
  end

  def message_count
    results.count
  end
end
```

### Result Model

```ruby title="app/models/robot_lab_result.rb"
class RobotLabResult < ApplicationRecord
  belongs_to :thread,
             class_name: "RobotLabThread",
             foreign_key: :session_id,
             primary_key: :session_id

  validates :session_id, presence: true
  validates :robot_name, presence: true
  validates :sequence_number, presence: true,
                              numericality: { only_integer: true, greater_than_or_equal_to: 0 }

  default_scope { order(sequence_number: :asc) }

  def output_messages
    (output_data || []).map { |d| RobotLab::Message.from_hash(d.symbolize_keys) }
  end

  def tool_call_messages
    (tool_calls_data || []).map { |d| RobotLab::Message.from_hash(d.symbolize_keys) }
  end

  def to_robot_result
    RobotLab::RobotResult.new(
      robot_name: robot_name,
      output: output_messages,
      tool_calls: tool_call_messages,
      stop_reason: stop_reason
    )
  end
end
```

## Best Practices

### 1. Use Service Objects

```ruby title="app/services/chat_service.rb"
class ChatService
  def initialize(user:)
    @user = user
  end

  def process(message)
    robot  = SupportRobot.build
    result = robot.run(message)

    {
      response: result.last_text_content,
      robot_name: result.robot_name
    }
  end

  def process_with_network(message)
    support_robot = SupportRobot.build
    billing_robot = BillingRobot.build

    network = RobotLab.create_network(name: "customer_service") do
      task :support, support_robot, depends_on: :none
      task :billing, billing_robot, depends_on: :optional
    end

    result = network.run(message: message, user_id: @user.id)

    {
      response: result.value.last_text_content,
      robot_name: result.value.robot_name
    }
  end
end
```

### 2. Handle Errors

```ruby
def create
  result = ChatService.new(user: current_user).process(params[:message])
  render json: result
rescue RobotLab::Error => e
  render json: { error: e.message }, status: :unprocessable_entity
rescue StandardError => e
  Rails.logger.error("Chat error: #{e.message}")
  render json: { error: "An error occurred" }, status: :internal_server_error
end
```

### 3. Rate Limiting

```ruby
class ChatController < ApplicationController
  before_action :check_rate_limit

  private

  def check_rate_limit
    key = "chat_rate:#{current_user.id}"
    count = Rails.cache.increment(key, 1, expires_in: 1.minute)

    if count > 10
      render json: { error: "Rate limit exceeded" }, status: :too_many_requests
    end
  end
end
```

## Next Steps

- [Building Robots](https://madbomber.github.io/robot_lab/guides/building-robots/) - Robot patterns
- [Creating Networks](https://madbomber.github.io/robot_lab/guides/creating-networks/) - Network configuration
