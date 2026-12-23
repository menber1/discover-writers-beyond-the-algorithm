---
# C:/Users/user1/Projects/website/Discover_Writers_Beyond_the_Algorithm_Website\content\automating_rss_collection\index.md 
title: "Automating RSS Collection"
description: "How to schedule rss_fetcher.exe with Windows Task Scheduler for automated background RSS collection."
layout: "single"
draft: false
---

# Automating RSS Collection

Discover: Writers Beyond the Algorithm can automatically collect RSS feeds in the background.

## Windows Task Scheduler

Launch Task Scheduler.

![Launch application](image/task_scheduler_start.png)

Create a new folder named MyTask (or any name you prefer).

![Launch application](image/menu_create_myfolder.png)

![Launch application](image/dialog_create_myfolder.png)

Click "Create Basic Task..."

![Launch application](image/click_basic_task.png)

Enter a task name and description (optional), then click "Next."

![Launch application](image/create_basic_task_step_1.png)

Select "When I log on" and click "Next."

(In this example, "When I log on" is selected, but you can choose any schedule that works best for you.)

![Launch application](image/create_basic_task_step_2.png)

Select "Start a program" and click "Next."

![Launch application](image/create_basic_task_step_3.png)

Click "Browse..." to open the file selection dialog.

![Launch application](image/create_basic_task_step_4.png)

Select rss_fetcher.exe in the application's root folder, then click "Open"

![Launch application](image/create_basic_task_step_5.png)

Click "Finish."

![Launch application](image/create_basic_task_step_6.png)

With this setup, rss_fetcher.exe will now run in the background when you log in.

![Launch application](image/create_basic_task_step_7.png)

