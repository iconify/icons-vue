<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n31ng1brf.css';
import '../../css/b/bgz-cjbhy.css';
import '../../css/m/mmjov906z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n31ng1brf"/><path class="bgz-cjbhy"/><path class="mmjov906z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:waves-vertical" /></template>
