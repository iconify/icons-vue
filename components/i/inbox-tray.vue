<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xftrecc6u.css';
import '../../css/d/dmmvkybgd.css';
import '../../css/t/t-_ro7xsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xftrecc6u"/><path class="dmmvkybgd"/><line x1="12" x2="12" y1="6.5" y2="11"/><path class="t-_ro7xsc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:inbox-tray" /></template>
