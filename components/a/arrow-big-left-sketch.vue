<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p1hy5ojnw.css';
import '../../css/w/wpx2c3m-c.css';
import '../../css/j/j6trv5bwz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p1hy5ojnw"/><path class="wpx2c3m-c"/><path class="j6trv5bwz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-big-left-sketch" /></template>
