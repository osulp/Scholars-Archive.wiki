## Day 1

### The Actor Stack

**How to inspect the actor stack in Hyrax**

The `logging_actor` can be placed at the top of the actor stack, and it will log any actors being called and if their return value was false. Source code for `logging_actor` https://github.com/RepoCamp/asc2018/compare/logging_actor

**Extending the actor stack in Hyrax**
https://github.com/RepoCamp/asc2018/wiki/Extending-Hyrax#extending-the-actor-stack

**Examples of invocation patterns in the actor stack**
http://samvera.github.io/actor_stack.html#control-flow-examples-and-invocation-patterns

### Sidekiq Reliability

When a Sidekiq process is crashed, the fetched jobs by that Sidekiq process which are not yet finished get lost forever when using `basic_fetch` strategy that comes with the open source version of Sidekiq. On the other hand,
`super_fetch` strategy available in Sidekiq Pro can help with reliability of background processes. Source:
https://blog.bigbinary.com/2018/05/08/increase-reliability-of-background-job-processing-using-super_fetch-of-sidekiq-pro.html

## Day 2

### Workflow exercises

**Set workflow for `Default Admin Set` to workflow with name `one_step_mediated_deposit`**

```
2.4.2 : > Hyrax::Workflow::WorkflowImporter.load_workflows
2.4.2 : > admin_set = AdminSet.first
2.4.2 : > admin_set.permission_template # What's a permission template? 
2.4.2 : > admin_set.permission_template.available_workflows
2.4.2 : > admin_set.permission_template.active_workflow
2.4.2 : > osmd = admin_set.permission_template.available_workflows.find_by_name("one_step_mediated_deposit")
2.4.2 : > Sipity::Workflow.activate!(permission_template: admin_set.permission_template, workflow_id: osmd.id)
2.4.2 : > admin_set.permission_template.active_workflow
```

**Inspect active workflow in admin set with title `Environmental Health`**

```
irb(main):011:0> eh = AdminSet.where(title: "Environmental Health").first
=> #<AdminSet id: "vq27zn406", title: ["Environmental Health - MPH"], description: [], creator: ["admin_set_owner"], access_control_id: "efba7fe5-7c08-41b9-bb20-a606de6fde9c", representative_id: nil, thumbnail_id: nil>
irb(main):012:0> eh.permission_template.active_workflow
=> #<Sipity::Workflow id: 24, name: "emory_one_step_approval", label: "One-step approval tailored for Emory", description: "A single-step workflow for mediated deposit in whi...", created_at: "2018-03-31 00:05:24", updated_at: "2018-03-31 00:05:27", permission_template_id: 8, active: true, allows_access_grant: false>
irb(main):013:0> geh = AdminSet.where(title: "Global Environmental Health - MPH").first
=> #<AdminSet id: "8910jt56k", title: ["Global Environmental Health - MPH"], description: [], creator: ["admin_set_owner"], access_control_id: "bb8ad7ed-e57a-45dc-ad5a-3ec5c34ec36c", representative_id: nil, thumbnail_id: nil>
irb(main):014:0> geh.permission_template.active_workflow
=> #<Sipity::Workflow id: 36, name: "emory_one_step_approval", label: "One-step approval tailored for Emory", description: "A single-step workflow for mediated deposit in whi...", created_at: "2018-03-31 00:05:43", updated_at: "2018-03-31 00:05:48", permission_template_id: 12, active: true, allows_access_grant: false>
```

Observation:
Each adminset has a permission template: it manages what workflows are available

**More custom workflow examples:**

* Workflow with two step mediated deposit https://github.com/curationexperts/laevigata/blob/master/config/workflows/laney_graduate_school.json

* Workflow with takedown example https://github.com/pulibrary/plum/blob/master/config/workflows/books_workflow.json

* Workflow with draft state example
https://github.com/RepoCamp/asc2018-team1/blob/master/config/workflows/simple_deposit_workflow.json

**Class notes:**

https://github.com/RepoCamp/asc2018/wiki/Workflows

**Footer with version**
https://github.com/RepoCamp/asc2018-team1/commit/ec71bc409fa2c138cd922479097d00427a3d777e

## Day 3

### Intro to Valkyrie:

* The main purpose of Valkyrie is to have a new layer on top of Fedora and Solr. This could be used in hyrax as a gem, which would basically be replacing `ActiveFedora` and allow hyrax to switch fedora with other backends to store metadata and files.
* Valkyrie is based on the Active record pattern and the data mapper pattern. Change sets in Valkyrie is used in place of simple forms or hydra forms.
* Figgy is a classic hydra head with valkery
* Intro to Valkyrie Slides https://docs.google.com/presentation/d/14WcElDnLyFiiXafMqxHeyvbbG7gfzJ4v-9wCTMIn0I4/edit#slide=id.p

**Valkyrie based apps in production and in current development**
* Production application on Valkyrie https://github.com/pulibrary/figgy
* Penn state’s in progress app https://github.com/psu-libraries/cho

### Additional notes:
* Abstraction clauses 
* Dry-rb, see Dry-transaction gem
* Trailblazer
* Shared specs in figgy (https://github.com/pulibrary/figgy/tree/master/spec/shared_specs) Spec/adapters/bagit/

### More resources:
http://samvera.github.io/