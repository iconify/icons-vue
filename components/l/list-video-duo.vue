<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sga0v0bji.css';
import '../../css/x/xd2ijmb4k.css';
import '../../css/x/x7q-0h59l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sga0v0bji wm-a"/><path class="xd2ijmb4k"/><path class="wm-a x7q-0h59l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:list-video-duo" /></template>
