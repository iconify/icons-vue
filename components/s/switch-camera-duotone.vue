<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/y/y4zq59dkx.css';
import '../../css/o/ofnvzuaub.css';
import '../../css/l/l7tz4wtzp.css';
import '../../css/y/yvvughe_s.css';
import '../../css/e/eyag5ccvo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="y4zq59dkx"/><path class="ofnvzuaub"/><path class="l7tz4wtzp"/><path class="yvvughe_s"/><path class="eyag5ccvo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:switch-camera-duotone" /></template>
