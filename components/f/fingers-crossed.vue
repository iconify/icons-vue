<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/em00lgcqz.css';
import '../../css/i/iu0uzwp_x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="em00lgcqz"/><line x1="18.25" x2="18.25" y1="13.25" y2="14.75"/><path class="iu0uzwp_x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fingers-crossed" /></template>
