<html>
  <head>
    <script src="https://aframe.io/releases/1.4.0/aframe.min.js"></script>
    <script src="https://cdn.jsdelivr.net/gh/AR-js-org/AR.js/aframe/build/aframe-ar.js"></script>
  </head>

  <body style="margin: 0; overflow: hidden;">
    <a-scene embedded arjs>
      
      <!-- Marker -->
      <a-marker preset="hiro">
        
        <!-- Your object -->
        <a-box position="0 0.5 0" material="color: white"></a-box>
        
        <!-- Text overlay -->
        <a-text value="Take more..." position="0 1 0" align="center"></a-text>
      
      </a-marker>

      <!-- Camera -->
      <a-entity camera></a-entity>
    </a-scene>
  </body>
</html>
