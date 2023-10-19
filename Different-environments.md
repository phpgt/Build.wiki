Having a single file to define all of your client-side build requirements has limitations when different environments are used. For example, when deploying your project to production, you may want to have a different build step for a particular task, such as compiling JavaScript without dev tools like source maps.

It's possible to provide build overrides for different environments for individual [task blocks]

[task blocks]: Build-tasks#task-blocks