### Customize Wizard

In order to achive custom wizard, please modify _wizard.html.erb:

_Example of Vertical Wizard_:


<img width="689" alt="image" src="https://github.com/user-attachments/assets/50c5c4e4-0c54-400b-b4f1-903f705724b3" />


```erb
<style>
    .vertical-wizard {
        display: flex;
        flex-direction: column;
        gap: 10px;
        padding-left: 25px;
    }

    .milestone {
        position: relative;
        padding: 5px 0;
    }

    .milestone-content {
        display: flex;
        flex-direction: column;
    }

    .milestone-title {
        font-weight: bold;
        font-size: 1.1em;
        color: #333;
    }

    .milestone-description {
        font-size: 0.9em;
        color: #666;
        margin-top: 4px;
    }

    .milestone.active .milestone-title {
        color: white;
    }

    .milestone:not(:last-child)::before {
        content: '';
        position: absolute;
        left: -15px;
        top: 12px;
        bottom: -22px;
        width: 2px;
        background-color: #ccc;
    }

    .milestone.active::before {
        background-color: #007bff;
    }

    .milestone::after {
        content: '';
        position: absolute;
        left: -22px;
        top: 10px;
        width: 12px;
        height: 12px;
        background-color: #ccc;
        border-radius: 50%;
        border: 2px solid #fff;
        z-index: 1;
    }

    .milestone.active::after {
        background-color: #007bff;
    }
</style>

<div class="schoolgirl-uniform-step-wizard vertical-wizard">
  <% form.steps.each_with_index do |step, index| %>
    <% step_config = form.steps_details[step.to_sym] %>
    <% title = step_config.is_a?(Hash) ? (step_config[:title] || step) : (step_config || step) %>
    <% description = step_config.is_a?(Hash) ? step_config[:description] : nil %>

    <div class="milestone <%= 'active' if form.current_step_index >= index %>">
      <div class="milestone-content">
        <span class="milestone-title"><%= title %></span>
        <% if description.present? %>
          <span class="milestone-description"><%= description %></span>
        <% end %>
      </div>
    </div>
  <% end %>
</div>

```