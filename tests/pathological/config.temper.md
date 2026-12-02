# kelpto-pathological-tests

kelpto-md's linearity tests on pathological inputs. A library of its
own so the quick tier can leave them out, since their timing flakes
under load. Nothing depends on it, and it isn't published.

    export let name = "kelpto-pathological-tests";
    export let requireTry = true;
