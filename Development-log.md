## 02/22

Woke up thinking about expression evaluators, and how I find myself approaching Pd now after a few years of mostly coding with text.

![pd](https://github.com/matthewscharles/metasound-branches/raw/main/docs/Pd_implementations/SaH_audiorate_Pd.png)

- [Sample and hold example](https://github.com/matthewscharles/metasound-branches/blob/main/docs/Pd_implementations/SaH_Pd.md)


## 02/21

Now that the first version of the project is complete and released on Fab, I feel a bit of freedom to explore some other topics with the confidence that the code will run and can be distributed.

There is still a bit of work to do around refactoring the code to fit with the current standard MetaSound nodes.

Currently turning my attention to sequences and arrays:
- [Project](https://github.com/users/matthewscharles/projects/5)

Some of the most satisfying developments have been around handling arrays, which have always been a little difficult to approach given that the variables can only be set from one place on the graph. 

My solution this week has been to develop something like the `Value` node for other types (very similar to `Route`).  The array is stored at the input and held until another process is performed. This currently exists in the Array Reverse node that I have created, and I think it could be used as a template for other processes -- first of all, an `Array Route` node as a basic building block.