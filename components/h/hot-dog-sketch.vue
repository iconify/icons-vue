<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/qvvegsb7u.css';
import '../../css/e/erlcazbwp.css';
import '../../css/p/pg42j3b3c.css';
import '../../css/l/l46-o1bsu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="qvvegsb7u"/><path class="erlcazbwp wm-k"/><path class="pg42j3b3c wm-k"/><path class="l46-o1bsu wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hot-dog-sketch" /></template>
