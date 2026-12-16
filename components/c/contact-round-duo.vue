<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xwv7yviny.css';
import '../../css/h/hbl7pjx8z.css';
import '../../css/m/mbcrzs1oh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xwv7yviny"/><path class="hbl7pjx8z wm-a"/><path class="mbcrzs1oh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:contact-round-duo" /></template>
