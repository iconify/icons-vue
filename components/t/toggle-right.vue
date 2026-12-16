<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pjqa07bbp.css';
import '../../css/s/skqzgzjwd.css';
import '../../css/z/z59j-ib0g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pjqa07bbp"/><path class="skqzgzjwd wm-a"/><path class="wm-s z59j-ib0g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:toggle-right" /></template>
