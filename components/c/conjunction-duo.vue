<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qvnq-4bzg.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/aw4yrvbvo.css';
import '../../css/i/iyuyisvdv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qvnq-4bzg secondary"/><g class="dt0cm9dhy primary"><path class="aw4yrvbvo"/><path class="iyuyisvdv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:conjunction-duo" /></template>
