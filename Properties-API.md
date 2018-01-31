```
// Image Property

/src
  /view
    /index.js
  /edit
    /index.js
  /proptypes.js


// src/view/index.js

(data) => (
  <img src={data.src} alt={data.alt} />
)


// src/edit/index.js

({ data, onChange }) => (
  <div>
    <form>
      <input value="{data.src}" />
      <input value="{data.alt}" />
      <button onClick={onChange}>
    </form
  </div>
)


// src/proptypes.js

export default const ttProperties = {
  src: {
    type: "text",
    minLength: 0,
    maxLength: 10,
  }
  alt: "text"
}




// Consuming section
import { ImageProperty } from "tentales-properties"

const GenericHero = () => {
  <ImageProperty {...image} />
}

export default exportTtPropertiesToPropTypes(GenericHero, {
  image: ImpageProperty.imageProperties
})


// exportTtPropertiesToPropTypes
(section, ttProps) => {
  section.propTypes = convertTtPropsToProptypes(ttProps)
  section.ttProps = ttProps
  return section
}
```