1. Merge a PR that updates the version in `Cargo.toml`, such as https://github.com/kampersanda/sucds/pull/92.
2. Create a new tag, such as:

   ```
   git tag v0.8.1 && git push origin v0.8.1
   ```

3. Create a new release from the tag, such as https://github.com/kampersanda/sucds/releases/tag/v0.8.1.
4. (CI) Publish the new crate through GitHub Actions.