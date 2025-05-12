### Custom step names and descriptions

<img width="683" alt="image" src="https://github.com/user-attachments/assets/450f4982-3a88-4412-a171-ba2e7f8dace8" />



#### 1. In your Form define method:

```ruby
def self.steps_details
  {
    first: 'Credentials', 
    second: { title: 'Personal Details' },
    third: { title: 'Contact Information', description: 'Some cool info we want you to provide' }
  }
end
```

Key corresponds to step name you have provided in `steps %w[...]`

#### 2. Modify _wizard.html.erb to display needed custom fields:

```erb
<styles>
  // your custom styles here
</styles>

<div class="schoolgirl-uniform-step-wizard vertical-wizard">
  <% form.steps.each_with_index do |step, index| %>
    <% step_config = form.steps_details[step.to_sym] %>
    <% title = step_config.is_a?(Hash) ? (step_config[:title] || step) : (step_config || step) %>
    <% description = step_config.is_a?(Hash) ? step_config[:description] : nil %>

    <div class="milestone <%= 'active' if form.current_step_index >= index %>">
      <div class="milestone-content">
        <span class="milestone-title"><%= title %></span>
        <% if description.present? %>
          <br>
          <span class="milestone-description"><%= description %></span>
        <% end %>
      </div>
    </div>
  <% end %>
</div>
```
