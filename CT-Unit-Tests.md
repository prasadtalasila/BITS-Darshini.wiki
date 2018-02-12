
**NOTE**: Either perform a JUnit + Mockito - based unit tests with no Spring auto-wiring or perform Spring integration tests with use of autowiring. Don't mix these two.

When we mix autowiring with test doubles from Mockito, autowiring wins and the code throws an exception.

---

Writing Unit Tests for BITS Darshini
