<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/ct-9m0bhu.css';
import '../../css/v/vq9fs4bdm.css';
import '../../css/c/cb8wb1bfk.css';
import '../../css/o/o-4g__bjy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ct-9m0bhu wm-k"/><rect class="vq9fs4bdm wm-k"/><path class="cb8wb1bfk wm-k"/><path class="o-4g__bjy wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:caravan" /></template>
