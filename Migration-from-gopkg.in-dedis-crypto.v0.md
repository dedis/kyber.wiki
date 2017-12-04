Migration from v0
-----------------

The repository was renamed from github.com/dedis/crypto to github.com/dedis/kyber.

The current master is essentially a large clean up of the v0 version, with significant API
changes but not semantic changes. Thus significant changes are required, but generally code
that worked before still works the same way once it compiles again.

+ All references to `abstract.XXX` are now moved up to the top level
  `kyber.XXX`. For example, v1 uses now `kyber.Group` instead of
  `abstract.Group`.
+ `kyber.Suite` does not exist anymore. Now each package should declare its own
  top level package `Suite` interface declaring the functionalities needed by
  the package. One example is the `share/vss` package:
  ```go
      // Suite defines the capabilities required by the vss package.
      type Suite interface {
          kyber.Group
          kyber.HashFactory
      }
  ```
+ `Hash() hash.Hash` is now `kyber.HashFactory`.
+ The order of arguments for `Point.Mul()` has changed. It now follows the
  mathematical additive notation with the scalar in front:
  `Mul(kyber.Scalar, kyber.Point) kyber.Point`
+ The Cipher interface and implementations have been replaced by the XOF interface and implementations.

+ Some packages, structs and methods have been renamed:
    - `ed25519` to `group/edwards25519`
    - `config/KeyPair` to `util/key/Pair`
    - `proof/DLEQProof` -> `proof/dleq/Proof`

+ Many utility functions have been moved to `util/`. For example, the `subtle`
  package in now in `util/subtle/`.
