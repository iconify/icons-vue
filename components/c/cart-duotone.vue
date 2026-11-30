<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d3mjpebky.css';
import '../../css/g/gyrh34b9h.css';
import '../../css/w/w47-mzbio.css';
import '../../css/m/m_yxe9b4r.css';
import '../../css/p/pz9e_6cdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d3mjpebky"/><path class="gyrh34b9h"/><path class="w47-mzbio"/><path class="m_yxe9b4r"/><path class="pz9e_6cdy"/><path class="gyrh34b9h"/><path class="w47-mzbio"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cart-duotone" /></template>
