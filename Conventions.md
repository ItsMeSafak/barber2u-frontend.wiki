
# Conventions
The following conventions will be taken into account whenever front-end **merge requests** have been made by developers. Since we are making use of the **Airbnb** conventions, references to these conventions can be seen underneath.

These conventions, regarding with front-end, can be separated into two categories:
- React/TypeScript (TSX)
	- [JavaScript (ES6) conventions](https://github.com/airbnb/javascript)
	- [React/JSX conventions](https://github.com/airbnb/javascript/tree/master/react)
- CSS (SCSS)
	- [CSS in JavaScript](https://github.com/airbnb/javascript/tree/master/css-in-javascript)
	- [CSS/SASS (SCSS)](https://github.com/airbnb/css)

## Index
- [1. React/TypeScript (TSX)](#user-content-1-reacttypescript-tsx)
	- [1.1 Naming Conventions](#user-content-11-naming-conventions)
	- [1.2 Component/Function Structure](#user-content-12-componentfunction-structure)
	- [1.3 JSDoc](#user-content-13-jsdoc)
	- [1.4 Imports](#user-content-14-imports)
	- [1.5 Hooks](#user-content-15-hooks)
- [2. CSS (SCSS)](#user-content-2-css-scss)
	- [2.1 styles.module.scss](#user-content-21-stylesmodulescss)

## 1. React/TypeScript (TSX)
### 1.1 Naming Conventions
#### 1.1.1 Directory
**Component directory names** should **not** contain:
- **camelCase**, use dashes to separate instead.
- The **type name** of the component, avoid redundancy.
- **Capital letters** and **digits**.

**Examples:**
```
❌ : 📁 contactPage
❌ : 📁 contact-page
✔️ : 📁 contact

❌ : 📁 headerPartial
❌ : 📁 header_partial
✔️ : 📁 header-partial

❌ : 📁 buttonComponent
❌ : 📁 button_component
✔️ : 📁 button
```

#### 1.1.2 File
**Component (function) names** should **always contain** the component type and **never contain**:
- **camelCase**, use PascalCase to separate instead.
- **Dashes**, **under scores** and **digits**.

**Generic function names** should **never contain**:
- **PascalCase**, use camelCase to seperate instead.
- **Dashes**, **under scores** and **digits**.

The component type can be either:
- **Page**, if it is a page component.
- **Component**, if it is a generic component.

If it is neither, it can be kept empty.

```js
const <ComponentName><ComponentType>: React.FC = () => {};

// We define Button"Component" since it is a generic component.
❌ : const buttonComponent: React.FC = () => {};	// Contains camelCase.
❌ : const button-component: React.FC = () => {};	// Contains dash.
❌ : const button_component: React.FC = () => {};	// Contains underscore.
✔️ : const ButtonComponent: React.FC = () => {};

// We define Home"Page" since it is a generic component.
❌ : const homePage: React.FC = () => {};			// Contains camelCase.
❌ : const home-page: React.FC = () => {};			// Contains dash.
❌ : const home_page: React.FC = () => {};			// Contains underscore.
✔️ : const HomePage: React.FC = () => {};

// We define only the component name since it is neither a page nor a component.
❌ : const header: React.FC = () => {};				// Contains no PascalCase.
❌ : const header1: React.FC = () => {};			// Contains digit/no PascalCase.
❌ : const header_1: React.FC = () => {};			// Contains underscore/digit.
✔️ : const Header: React.FC = () => {};
✔️ : const HeaderPartial: React.FC = () => {};

// We define the generic function name with camelCase.
❌ : const DoSomeStuff = (param1: string, param2: number): string => {};
❌ : const do_some_stuff: (param1: string, param2: number): string => {};
❌ : const doSomeStuff: (param1, param2) => {};
❌ : const doSomeStuff: (param1, param2): string => {};
❌ : const DOSOMESTUFF: (param1, param2): string => {};
✔️ : const doSomeStuff: (param1: string, param2: number): string => {};
```

### 1.2 Component/Function Structure
Whenever a component/function is being built, this should be placed underneath the **correct directory** inside a new directory (see [1.1 Naming Conventions](#user-content-11-naming-conventions)). The **component directory** should contain the following files at all times:
- 📝 **index.tsx**
- 📝 **styles.module.scss**
	- Can be removed if styling is not being used.

The **function** does **not** require a directory. Therefore you can only create a single file and place it under ``src/asset/functions/<file-name>.ts``. Notice that this file **must** be a TypeScript (.ts) file.

**Examples:**
```js
// Component directory example.
📁 <Directory name>
    |-- 📝 index.tsx
    |-- 📝 styles.module.scss

📁 home
    |-- 📝 index.tsx
    |-- 📝 styles.module.scss

// OR (if SCSS is not used).
📁 header-partial
    |-- 📝 index.tsx

// Generic Component (f.e. Generic Button).
📁 src
	|-- 📁 component
			|-- 📁 button
					|-- 📝 index.tsx
				    |-- 📝 styles.module.scss

// Generic Function (f.e. Icon related functions).
📁 src
	|-- 📁 asset
			|-- 📁 functions
					|-- 📝 other-stuff.ts
					|-- 📝 icon.ts

// Service Function (f.e. Auth service).
📁 src
	|-- 📁 asset
			|-- 📁 services
					|-- 📝 auth-service.ts

// Page Component (f.e. Home Page).
📁 src
	|-- 📁 pages
			|-- 📁 home
					|-- 📝 index.tsx
				    |-- 📝 styles.module.scss

// Page Component (f.e. Home Page without styling).
📁 src
	|-- 📁 pages
			|-- 📁 home
					|-- 📝 index.tsx

// Nested Page Component (f.e. Contact Component in Home Page).
📁 src
	|-- 📁 pages
			|-- 📁 home
					|-- 📁 contact
							|-- 📝 index.tsx
						    |-- 📝 styles.module.scss
					|-- 📝 index.tsx
				    |-- 📝 styles.module.scss
```

#### 1.2.1 Generic Components
A **generic component** is a component that:
- Has **only one** purpose.
- Can be used **almost anywhere** where needed.
- Contains **many properties** to keep it generic, thus making/keeping it generic.
- Does **not require** modification in code whenever the situation changes.
- Should **not depend** on other components.
- Should **not** display static information.

**Example:**
```js
// button/index.tsx (not in this project)
// For other references, @see src/component/logo/index.tsx

// Notice that react related imports should be at top level at all times.
import React, { useState, useEffect, useCallback } from "react";

// Notice that the relative styles file is always imported at the end of all imports.
import styles from "./styles.module.scss";

// The component property interface.
interface ComponentProps {
	text: string;
	color: string;
	onClickFunction: () => void;
};

// Notice the component name "ButtonComponent", although the component directory is called "button".
// Only "props" should be passed here as parameter.
const ButtonComponent: React.FC<ComponentProps> = (props) => {
	// And then the "props" should be destructured here.
	// This could have been done above instead of props, but for the sake of convenience,
	// it is used here.
	const { text, color, onClickFunction } = props;

	// Notice that "useState" comes after the props destructuring.
	const [styleClassName, setStyleClassName] = useState(styles.unknownColor);

	// Notice that this function is being used as dependency (inside []) in the "useEffect" hook.
	// Hence the order of the functions below.
	const someDemoFunction = useCallback(() => {
		console.log("Demo purposes only!");
		console.log(`New color is ${color}`);
		callOtherDemoFunction();
		
		// Notice that the dependency should be given.
		// Whenever the 'color' variable changes/updates, this callback will be called.
	}, [color]);
	
	// Do stuff when the component is loaded/updated or eventually removed.
	// Notice that the "useEffect" hook is called before any other function
	// and may be called after/before any react hook.
	useEffect(() => {
		// Notice the one liner since the if-condition has only one execution.
		if (color === "red") setStyleClassName(styles.redColor);
		someDemoFunction();
		
		// This return statement is used to cleanup functions if required.
		// In this case, there is nothing to cleanup, but if we would like to,
		// this can be written like this:
		return () => {
			someDemoFunction();
		};

	// Notice that two dependencies are specified since we call them both inside this hook.
	// Since 'someDemoFunction' is a function and is called here,
	// it should be given as a dependency.
	// Therefore this function is being wrapped inside another react hook 'useCallBack' above.
	}, [color, someDemoFunction]);

	// Notice the order of the function,
	// right after the other function where this function gets called.
	const callOtherDemoFunction = () => console.log("Demo purposes only!!!");
	
	// Notice that the "return" method is always at the bottom.
	return (
		<a
			className={styleClassName}
			role="button"
			tabIndex={0}
			onClick={onClickFunction}
			aria-hidden="true"
			>
			{text}
		</a>
	);
};

// Used to export the component by default.
export default ButtonComponent;
```

#### 1.2.2 Page Components
A **page component** is a component that:
- Is a **page**.
- Is used by the route as a **component**.
- May contain **multiple properties** to cover any scenario.
- May **require** modification in code whenever the situation changes.
- May display **static** information.

**Example:**
```js
// @see src/pages/error-page/index.tsx

// Notice the react import grouping.
import React from "react";
import { Link } from "react-router-dom";

// Notice the '{ }' package import grouping.
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { Row, Col, Card, Button } from "antd";

// Notice the '{ }' relative path import grouping.
import { getErrorStatus } from "../../asset/functions/error";
import { getIconByPrefixName } from "../../asset/functions/icon";

// Notice the style import.
import styles from "./styles.module.scss";

interface ComponentProps {
	code: number;
	returnUrl: string;
	message?: string;
	description?: string;
	color?: string;
	iconPrefix?: string;
	iconName?: string;
};

// Since it is a page, notice that the "Page" text is right after the name of the page.
const ErrorPage: React.FC<ComponentProps> = (props) => {
	const { code, returnUrl } = props;
	
	// Notice that this function has been created in order to avoid a messy return function.
	// For other references within the project,
	// @see src/templates/header-partial/index.tsx
	const renderError = (
		error:
			|	{
					code: number;
					message: string;
					description: string;
					color: string;
					iconPrefix: string;
					iconName: string;
				}
			| undefined
		) => (
			<Card className={styles.card}>
				<Col span={24}>
					<FontAwesomeIcon
						icon={getIconByPrefixName(
							// Since these attributes are optional (?),
							// these cannot be destructured above.
							// Therefore 'error?.' is used.
							error?.iconPrefix,
							error?.iconName
						)}
						color={error?.color}
						size="6x"
					/>
					<h2 className={styles.errorCode}>
						{code} - {error?.message}
					</h2>
				</Col>
				<Col span={24}>
					<h3 className={styles.errorMessage}>{error?.description}</h3>
					<Link to={returnUrl}>
						<Button type="ghost" size="large">
							Return
						</Button>
					</Link>
				</Col>
			</Card>
		);

	// Notice that the return function is tiny in size.
	// Therefore huge elements that require multiple lines are covered inside function(s).
	// For other references within the project,
	// @see src/templates/header-partial/index.tsx
	return (
		<Row className={styles.container} justify="center">
			{renderError(getErrorStatus(code))}
		</Row>
	);
};

export default ErrorPage;
```

#### 1.2.3 Generic Functions
A **generic function** is a function that:
- Is a TypeScript file that **may** contain multiple functions related to a subject.
- Can be used in **any component** whenever required.
- Must be as **generic** as possible to do actions dynamically.

**Example:**
```js
// @see src/asset/functions/icon.ts
// For other references, @see src/asset/functions/error.ts

import {
	findIconDefinition,
	IconDefinition,
	IconLookup,
	IconName,
	IconPrefix,
} from "@fortawesome/fontawesome-svg-core";
import {
	faBars,
	faCut,
	faExclamationTriangle,
} from "@fortawesome/free-solid-svg-icons";

// This function can be imported anywhere in the project
// and be called at any time.
export const icons = {
	faCut,
	faBars,
	faExclamationTriangle,
};

// This function can be imported anywhere in the project
// and be called at any time with the required parameters.
export const getIconByPrefixName = (
		prefix: string | undefined,
		name: string | undefined
	): IconDefinition => {
		const iconPrefix = prefix === undefined || prefix === "" ? "fas" : prefix;
		const iconLookup: IconLookup = {
		prefix: iconPrefix as IconPrefix,
		iconName: name as IconName,
	};
	return findIconDefinition(iconLookup);
};
```

#### 1.2.4 Services
A **service** is a service that:
- Its purpose is **only** to handle API calls/logic.
- Is a TypeScript file that **may** contain multiple functions.
- Can be used in **any component** whenever required.

**Example:**

```js
// services/auth-service.ts (not in this project)
const API_URL = `${process.env.REACT_APP_API_URL}/api/auth/signin`;

// The sign in function created in auth-service.ts
export const signIn = (user: User) => {
	return fetch(API_URL, {
		method: "POST",
		headers: {
			"Accept": "application/json",
			"Content-Type": "application/json",
		},
		body: JSON.stringify({
			email: user.email,
			password: user.password
		})
	})
	.then(response => response.json())
	.catch(e => {
		console.log(e);
	});
};
```

Above you can see the auth service which has the function **signIn()**. The sign in function is accessible from every file. In the code snippet below you can see how the Login component imports the signin function to use it. Note that the service is a plain **TypeScript** file while the login component is a **TSX** file.

```js
// login-page/index.tsx (not in this project)

import { signIn } from "../../asset/services/auth-service";

const LoginPage: React.FC = () => {
	const handleSignIn = () => {
		signIn("test")
			.then(response => {
				// Do stuff with the response.
			});
	};
	
	return(
		<button onClick={handleSignIn}>
			Sign in
		</button>
	);
};
```

### 1.3 JSDoc
Let's all work together towards having a understandable piece of code by describing your component with the use of JSDoc. It makes it easier to understand for your fellow colleagues! See code snippets below.

```js
/**
* This function returns the correct font awesome icon with the use of strings
* instead of having to use the font awesome icon object.
* 
* @param {string | undefined} prefix The prefix of the icon.
* @param {string | undefined} name The name of the icon.
* @returns {IconDefinition}
**/
export const getIconByPrefixName = (
	prefix: string | undefined,
	name: string | undefined
): IconDefinition => {
	const iconPrefix = prefix === undefined || prefix === "" ? "fas" : prefix;
	const iconLookup: IconLookup = {
		prefix: iconPrefix as IconPrefix,
		iconName: name as IconName,
	};
	return findIconDefinition(iconLookup);
};
```

```js
/**
* This function returns an error status object depending on the given error code.
* 
* @param {number} errorCode The code of the error to be shown.
* @returns {Object | undefined}
**/
export const getErrorStatus: (
	errorCode: number
) =>
	|
		{
			code: number;
			message: string;
			description: string;
			color: string;
			iconPrefix: string;
			iconName: string;
		}
	| undefined = (errorCode: number) =>
		ERROR_STATUSES.find((error) => error.code === errorCode);
```

### 1.4 Imports
Imports should be **grouped** in the following order (from **top** to **bottom**):
- React related imports should always be on **top** level.
	```js
			// Not grouped; empty line.
	❌ : 	import React from "react";
	
			import { BrowserRouter, Route, Switch } from "react-router-dom";

			// Wrong grouping; "Button" is not related to "React".
	❌ : 	import React from "react";
			import { Button } from "antd";
			import { BrowserRouter, Route, Switch } from "react-router-dom";
			
			// Correct.
	✔️ : 	import React, { useState } from "react";
			import { BrowserRouter, Route, Switch } from "react-router-dom";
	```
- Package (Ant-design/FontAwesome/etc.) components.
	```js
			// Not grouped; empty line.
	❌ : 	import { Layout } from "antd";
			
			import { faBars } from "@fortawesome/free-solid-svg-icons";
			import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
	
			// Non-package import; "function/icon" is not a package.
	❌ : 	import { Layout } from "antd";
			import { getIconByPrefixName } from "../asset/functions/icon";
			import { faBars } from "@fortawesome/free-solid-svg-icons";
			import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";

			// Wrong order; from big (line) to short (line).
	❌ : 	import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
			import { faBars } from "@fortawesome/free-solid-svg-icons";
			import { Layout } from "antd";
	
			// Correct.
	✔️ : 	import { Layout } from "antd";
			import { faBars } from "@fortawesome/free-solid-svg-icons";
			import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
	```
- Custom components (Navbar/Header/etc.).
	```js
			// Not grouped; empty line.
	❌ : 	import ErrorPage from "./pages/error-page";
			import DashboardPage from "./pages/dashboard-page";

			import HeaderPartial from "./template/header-partial";
			import FooterPartial from "./template/footer-partial";

			// Wrong order; from big (line) to short (line).
	❌ : 	import DashboardPage from "./pages/dashboard-page";
			import ErrorPage from "./pages/error-page";
			import HeaderPartial from "./template/header-partial";
			import FooterPartial from "./template/footer-partial";

			// Wrong grouping; no empty line between package & custom component.
	❌ : 	import { Button } from "antd";
			import ErrorPage from "./pages/error-page";
			import DashboardPage from "./pages/dashboard-page";
			import HeaderPartial from "./template/header-partial";
			import FooterPartial from "./template/footer-partial";
	
			// Correct.
	✔️ : 	import ErrorPage from "./pages/error-page";
			import DashboardPage from "./pages/dashboard-page";
			import HeaderPartial from "./template/header-partial";
			import FooterPartial from "./template/footer-partial";
	```
- Custom functions/assets/services.
	```js
			// Wrong grouping; no empty line custom component & asset.
	❌ : 	import ErrorPage from "./pages/error-page";
			import DashboardPage from "./pages/dashboard-page";
			import HeaderPartial from "./template/header-partial";
			import { ERROR_STATUSES } from "../asset/constants";

			// Wrong order; from big (line) to short (line).
	❌ : 	import { ERROR_STATUSES } from "../asset/constants";
			import { signIn } from "../asset/services/auth-service";
			import { getIconByPrefixName } from "../asset/functions/icon";
			
			// Correct.
	✔️ : 	import { signIn } from "../asset/services/auth-service";
			import { getIconByPrefixName } from "../asset/functions/icon";
			import { WIDTH_SCREEN_XL, ERROR_STATUSES } from "../asset/constants";
	```
- (S)CSS import should always be called as **styles** and be on **bottom** level.
	```js
			// Wrong grouping; no empty line custom component & (S)CSS.
	❌ : 	import ErrorPage from "./pages/error-page";
			import DashboardPage from "./pages/dashboard-page";
			import styles from "./styles.module.scss";

			// Wrong namespace; should be "styles".
	❌ : 	import styling from "./styles.module.scss";
			
			// Correct.
	✔️ : 	import styles from "./styles.module.scss";
	```

#### 1.4.1 Imports Example
Here is a complete real example which can be used as reference. Notice the orders within grouped imports; these are in the **shape of a stair**.
```js
import React, { useEffect, useState } from "react"; // This SHOULD be always on top.
import { Link } from "react-router-dom";

import { faCut } from "@fortawesome/free-solid-svg-icons";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { Row, Col, Card, Button } from "antd";
import { findIconDefinition, IconDefinition } from "@fortawesome/fontawesome-svg-core";

import ErrorPage from "../pages/error-page";
import LogoComponent from "../../component/logo";
import HeaderPartial from "../template/header-partial";
import FooterPartial from "../template/footer-partial";

import { getErrorStatus } from "../../asset/functions/error";
import { WIDTH_SCREEN_LG } from "../../asset/constants";
import { getIconByPrefixName } from "../../asset/functions/icon";

import styles from "./styles.module.scss";
```

### 1.5 Hooks
**Hooks are supported in @types/react from v16.8 up. The idea with hooks is that we are able to keep our code more functional and avoid class based components if not desired/needed.**

See https://reactjs.org/docs/hooks-intro.html for complete documentation.

#### 1.4.1 useState
```js
// `value` is inferred as a int.
// `setValue` is inferred as (newValue: int) => void.
const [count, setCounter] = useState(0);

// Example of updating the state.
<button onClick={() => setCount(count + 1)}>
	Click me
</button>
```

In the line above you can see that useState(0) returns a int where the first parameter **count** is the current state of the counter and setCounter is the method that will allow us to update the counter's state. We can use the setCounter method to update the state of **count** anywhere. The component and sub-components will be re-renderd everytime the setState(setCounter) is called.

On the rare occasions where you need to initialize a hook with a null-is value, you can make use of a generic and pass a union to correctly type your hook. See this instance:

```js
interface User = {
	email: string;
	id: string;
};

// The generic is the < >.
// The union is the User | null.
// Together, TypeScript knows, "Ah, user can be User or null".
const [user, setUser] = useState<User | null>(null);
```

#### 1.4.2 useEffect
```js
useEffect(() => {
	// Update the document title using the browser API
	document.title = `You clicked ${count} times`;
});
```

This snippet is based on the counter example from useState, but we added a new feature to it: we set the document title to a custom message including the number of clicks.

**What does `useEffect` do?** By using this Hook, you tell React that your component needs to do something after render. React will remember the function you passed (we’ll refer to it as our “effect”), and call it later after performing the DOM updates. In this effect, we set the document title, but we could also perform data fetching or call some other imperative API.

**Why is `useEffect` called inside a component?** Placing `useEffect`inside the component lets us access the `count` state variable (or any props) right from the effect. We don’t need a special API to read it — it’s already in the function scope. Hooks embrace JavaScript closures and avoid introducing React-specific APIs where JavaScript already provides a solution.

**Does `useEffect` run after every render?** Yes! By default, it runs both after the first render _and_ after every update. React guarantees the DOM has been updated by the time it runs the effects.

#### 1.4.3 Rules of Hooks
**Don’t call Hooks inside loops, conditions, or nested functions.** Instead, always use Hooks at the top level of your React function, before any early returns. By following this rule, you ensure that Hooks are called in the same order each time a component renders. That’s what allows React to correctly preserve the state of Hooks between multiple `useState` and `useEffect` calls.

**Don’t call Hooks from regular JavaScript functions.** Instead, you can:
- ✅ Call Hooks from React function components.

By following this rule, you ensure that all stateful logic in a component is clearly visible from its source code.

## 2. CSS (SCSS)
### 2.1 styles.module.scss
- Always contain **class name** selectors **only**; no ID selectors.
	```css
	❌ : 	#header {
				// CSS...
			};
			
	✔️ : 	.header {
				// CSS...
			};
	```
- Use **camelCase** for class names; no dashes/underscores.
	```css
	❌ : 	.header-menu {
				// CSS...
			};
			
	✔️ : 	.headerMenu {
				// CSS...
			};
	```
- **Do not** nest selectors **more than three levels** deep.
	```css
	❌ : 	.header {
				.menu {
					.item {
						.link {
							// CSS...
						};
					};
				};
			};
			
	✔️ : 	.header {
				.menu {
					.item {
						// CSS...
					};
				};
			};
	```
- Use ``0`` instead of ``none`` where ever possible.
	```css
	❌ : 	.header {
				border-radius: none;
			};
			
	✔️ : 	.header {
				border-radius: 0;
			};
	```
- Use only **one selector** per line.
	```css
	❌ : 	.header, .navbar, .item {
				// CSS...
			};
	
	✔️ : 	.header,
			.navbar,
			.item {
				// CSS...
			};
	```
- Group the ``@extend`` decorations above.
	```css
	❌ : 	.navbarMobile {
				margin: 0;
				padding: 0;
				@extend .navbar;
			};
			
	✔️ : 	.headerMenu {
				@extend .navbar;
				margin: 0;
				padding: 0;
			};
	```

- Prefix variable names that are intended to be used only within the same file with an underscore.
	```css
	❌ : 	$text-color-primary: red;
			
			.header {
				color: $text-color-primary;
			};
			
	✔️ : 	$_text-color-primary: red;
			
			.header {
				color: $_text-color-primary;
			};
	```