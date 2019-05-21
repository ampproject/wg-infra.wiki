# Developer Tooling
* **4x faster minified builds with [Closure compiler](https://github.com/google/closure-compiler) + [`nailgun`](https://github.com/facebook/nailgun)**

    <details>
      <summary>Running time improvements</summary>

    - **`gulp dist` (all extensions):**
        - **Linux:** [~7 minutes](https://gist.github.com/rsimha/f9a452fbc54df8d005ce366636857b27) → [~2.6 minutes](https://gist.github.com/rsimha/d92aa61bfbd7050f0d6ca5a8c3f1ca87)
        - **Macbook pro:** [~13 minutes](https://gist.github.com/rsimha/8348e8f6298a5d5c0e04f9d1c027e34d) → [~3.5 minutes](https://gist.github.com/rsimha/24a1e6042dcb67d671bc5594603d0df5)
        - **Travis CI:** [~35 minutes](https://travis-ci.org/ampproject/amphtml/jobs/523519073#L305) → [~8.2 minutes](https://travis-ci.org/ampproject/amphtml/builds/523583996#L313)


    - **`gulp dist` (no extensions):**
        - **Linux:** [~1 minute](https://gist.github.com/rsimha/e9b97d615e8febd7ebe52c5bc2f8d835) → [~30 seconds](https://gist.github.com/rsimha/ff51c01ed5073e37f538fd5accbb5253)
        - **Macbook pro:** [~2 minutes](https://gist.github.com/rsimha/e25b6ca91e6686788a99ff7c2676b94c) → [~45 seconds](https://gist.github.com/rsimha/b7f51f2c8ab139b0eaf6484ab85ff09c)
        - **Travis CI:** [~4 minutes](https://travis-ci.org/ampproject/amphtml/jobs/523232803#L437) → [~1.6 minutes](https://travis-ci.org/ampproject/amphtml/jobs/523331747#L346)


    - **`gulp check-types`:**
        - **Linux:** [~40 seconds](https://gist.github.com/rsimha/a1cf417a5037aaeebfa5cbb07845149d) → [~25 seconds](https://gist.github.com/rsimha/80203d04852d626db33a2e00de104140)
        - **Macbook pro:** [~1 minute](https://gist.github.com/rsimha/4ecf2ade03ec16826c66fd6edde43284) → [~40 seconds](https://gist.github.com/rsimha/87f560f5c0cbc33143b3149f27352581)
        - **Travis CI:** [~2 minutes](https://travis-ci.org/ampproject/amphtml/jobs/523223068#L1148) → [~1.3 minutes](https://travis-ci.org/ampproject/amphtml/jobs/523331743#L389)

    </details>

* **Automatic code styling with [Prettier](https://prettier.io/)**
* **Upgraded `gulp` to v4**
* **Upgraded Closure compiler to v20190301**

# Testing Improvements
* **Travis build matrix (separate build and test stages)**
    <details>
      <summary>Screenshot</summary>
      <img src="https://user-images.githubusercontent.com/26553114/58124637-b1f29f00-7bdc-11e9-9567-01e202efc988.png" width="600" hspace="30"/>
    </details>

* **Selenium-based [end-to-end tests](https://github.com/ampproject/amphtml/blob/master/build-system/tasks/e2e/README.md)**
    <details>
      <summary>Screenshot</summary>
      <img src="https://user-images.githubusercontent.com/26553114/58123579-28da6880-7bda-11e9-810c-6ec54bdc945f.png" width="800" hspace="30"/>
    </details>

* **Statuses in Github PRs**
    <details>
      <summary>Screenshot</summary>
      <img src="https://user-images.githubusercontent.com/26553114/58124367-119c7a80-7bdc-11e9-84a4-1bff0006a6b4.png" width="600" hspace="30"/>
    </details>

* **Tests on beta Chrome and Firefox (warning mode)**
* **Tests on beta Chrome and Firefox (warning mode)**
* **Tests on IE 11**
* **More Travis VMs**
* **Owners Checks**

# Releases
* **Release candidate (RC) build (a.k.a. next week's production build)**
    <details>
      <summary>Screenshot</summary>
      <img src="https://user-images.githubusercontent.com/26553114/58126196-6641f480-7be0-11e9-98e0-9a709eeb8080.png" width="600" hspace="30"/>
    </details>

* **Automated releases**

# WG Membership
We do not have any official WG members yet. If you are interested in membership please contact @rsimha.