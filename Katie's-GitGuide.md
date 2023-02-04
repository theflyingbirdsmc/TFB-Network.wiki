1. Create a new issue
2. Fill out the details
3. Open VScode and select GitHub in the left side panel
4. Find the issue and click the arrow (Start working on issue and checkout topic branch)
5. Make the changes needed to fix the issue
6. Test changes on servers to validate
 6.1 Start Flamecord via the terminal: `cd TFB-Flamecord`, `./start.sh`
 6.2 Repeat this for all servers needed
 6.3 If missing server.jar and/or plugins, run `gradle server`, `gradle plugins`
7. Commit the changes under Source control in the left side panel
 7.1 Only reversible commits (Only if its the same subject/change)
8. Push / Publish Branch / Sync Changes

9. When your issue have been fixed in your branch, create a new Pull Request in Github to merge into "dev".
10. Review changes and click "Create pull request".
![image](https://user-images.githubusercontent.com/6181362/216791188-63edf059-2369-4505-ad85-1325f1a54f40.png)

11. Fill out details and click "Create pull request" again
![image](https://user-images.githubusercontent.com/6181362/216791220-0aaddaec-9834-4241-b6e9-2117143166a5.png)

12. Wait for approval of pull request or bypass branch protection and merge pull request.