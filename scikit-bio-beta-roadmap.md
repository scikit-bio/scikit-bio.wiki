This page will cover the high-level steps needed to take scikit-bio from an alpha state, to a relatively API stable beta release. This release will coincide with SciPy 2015 in the beginning of July. The hope is to be at or very near to beta by the end of May to give ourselves time to publish a paper and wrap up any loose ends.

To achieve the quality of API that we expect from this package, there will be a large number of API changes which we will document and deprecate (where possible, though not all changes can be deprecated). If you are a current user of scikit-bio, we recommend using the latest 0.2.x release as the API will not change. The 0.3.x releases should be considered a fast moving target, but we will try to change only one aspect of the API at any given time to make this transition manageable. The 0.4.x releases should be considered very stable and will be a significant improvement of 0.2.x.

What this means:

## 0.2.x
 - alpha
 - stable API
 - critical bug fixes will be back-ported to this branch.

## 0.3.x
 - alpha
 - unstable API, frequent releases
 - these are the changes we need to achieve 0.4.x

## 0.4.x
 - beta
 - stable, consistent API, pending feedback
 