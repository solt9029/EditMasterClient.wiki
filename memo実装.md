renderかかないといけない

```jsx
import React, { Component } from 'react';
import { clear, drawBackgroundEffect } from '../utils/canvas';
import PlayerCanvas from './PlayerCanvas';

export default class PlayerBackgroundEffectsCanvas extends Component {
  ref = React.createRef();

  updateCanvas = () => {
    if (!this.ref.current) {
      return;
    }

    const { width, height, backgroundEffects } = this.props;
    const { ctx } = this.ref.current;
    clear(ctx, width, height);
    for (let i = backgroundEffects.length - 1; i >= 0; i--) {
      drawBackgroundEffect(
        ctx,
        backgroundEffects[i].isDon,
        backgroundEffects[i].playerWidth,
        backgroundEffects[i].playerHeight
      );
    }
  };

  render() {
    const { width, height } = this.props;

    return (
      <PlayerCanvas
        ref={this.ref}
        updateCanvas={this.updateCanvas}
        width={width}
        height={height}
      />
    );
  }
}

```

```jsx
import React, { Component } from 'react';
import Canvas from '../styled/Canvas';

export default class PlayerCanvas extends Component {
  ref = React.createRef();
  ctx = null;

  componentDidMount() {
    this.ctx = this.ref.current.getContext('2d');
    this.props.updateCanvas();
  }

  componentDidUpdate() {
    this.props.updateCanvas();
  }

  shouldComponentUpdate(nextProps) {
    if (
      this.props.width === nextProps.width &&
      this.props.height === nextProps.height
    ) {
      this.props.updateCanvas();
      console.log(this.props);
      console.log(nextProps);
      return false;
    }
    return true;
  }

  render() {
    const { width, height } = this.props;
    return <Canvas innerRef={this.ref} width={width} height={height} />;
  }
}

```