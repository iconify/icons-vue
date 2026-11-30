<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ucliq4bwc.css';
import '../../css/j/jncxi5hdb.css';
import '../../css/m/mptcd8b5i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ucliq4bwc"/><path class="jncxi5hdb"/><path class="mptcd8b5i"/><path class="jncxi5hdb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:airplay-duotone" /></template>
