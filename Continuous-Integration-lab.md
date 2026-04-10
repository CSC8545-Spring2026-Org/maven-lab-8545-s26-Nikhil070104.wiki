1.
<img width="1600" height="828" alt="image" src="https://github.com/user-attachments/assets/816b15d0-741b-4930-ae42-1b40a12fba87" />
I set up GitHub Actions for a Maven project. GitHub Actions automatically runs my build process whenever I push code to the repository.

2.
<img width="1600" height="810" alt="image" src="https://github.com/user-attachments/assets/8f9589f2-6119-4240-aa0c-c31f151439c9" />
I configured my GitHub Actions workflow to run automatically whenever I push code to the repository. "on: push" ensures that every time I commit and push changes from Eclipse, GitHub Actions automatically runs the Maven build and tests.

3.
<img width="1886" height="748" alt="image" src="https://github.com/user-attachments/assets/f9f84cf5-2e4e-4da0-9a5f-096ce7db6175" />
I added a scheduled trigger to my GitHub Actions workflow using cron syntax."cron: '*/5 * * * *'" ensure the workflow runs automatically every 5 minutes.

4. Choice board
<img width="1867" height="974" alt="image" src="https://github.com/user-attachments/assets/5d79c111-56a8-4d3a-a896-9134f5d9019c" />
For my choice board, I added a new step to my GitHub Actions workflow.The step prints a message to confirm the pipeline is running. This helped me understand how to customize workflows. When the workflow runs, the message appears in the logs, confirming that the custom step executes correctly.
