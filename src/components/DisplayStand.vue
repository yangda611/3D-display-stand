<template>
  <group>
    <TresMesh :position="[0, 0.5, 0]" cast-shadow receive-shadow>
      <TresCylinderGeometry :args="[2.5, 2.8, 1, 64]" />
      <TresMeshStandardMaterial
        color="#cccccc"
        :metalness="0.3"
        :roughness="0.5"
      />
    </TresMesh>

    <TresMesh :position="[0, 1.1, 0]" cast-shadow receive-shadow>
      <TresCylinderGeometry :args="[2, 2.5, 0.2, 64]" />
      <TresMeshStandardMaterial
        color="#0066cc"
        :metalness="0.7"
        :roughness="0.2"
      />
    </TresMesh>

    <TresMesh :position="[0, 1.25, 0]" receive-shadow>
      <TresCylinderGeometry :args="[1.9, 1.9, 0.1, 64]" />
      <TresMeshStandardMaterial
        color="#ffffff"
        :metalness="0.1"
        :roughness="0.8"
        emissive="#00aaff"
        :emissive-intensity="0.8"
      />
    </TresMesh>

    <TresMesh :position="[0, 0.5, 0]" rotation="[Math.PI / 2, 0, 0]">
      <TresRingGeometry :args="[2.9, 3.2, 64]" />
      <TresMeshBasicMaterial
        color="#00aaff"
        :transparent="true"
        :opacity="0.9"
        side="DoubleSide"
      />
    </TresMesh>
  </group>
</template>

<script setup>
</script>
