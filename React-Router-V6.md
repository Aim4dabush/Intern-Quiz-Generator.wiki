## Resources

- Website: [https://reactrouter.com/en/6.16.0/docs/en/v6/getting-started/overview](https://reactrouter.com/en/6.16.0/docs/en/v6/getting-started/overview)
- Web Dev Simplified: [https://youtu.be/Ul3y1LXxzdU?si=4rWMlXzZjTc7b7hi](https://youtu.be/Ul3y1LXxzdU?si=4rWMlXzZjTc7b7hi)

## Notes

- There are 2 ways to navigate pages within the app.
- The first way is with Link or NavLink.
  - Example `<Link to={"/"}>Home</Link>` or `NavLink to={"/"}>Home</NavLink>
- The only difference is that NavLink you are able to use classes and styles and Link you can't.
- The second way is you want to use it within a function or with a button click.
- You import useNavigate from react-router-dom.
- Within your functional component you use syntax `const navigate = useNavigate()`.
- Now inside your function or button handler you can use navigate like `navigate("/")`