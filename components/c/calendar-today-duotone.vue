<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/irrffbcbq.css';
import '../../css/s/sjgstzbof.css';
import '../../css/a/a8cyhwbdj.css';
import '../../css/j/j835zw5-z.css';
import '../../css/q/q7kpryb3v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="irrffbcbq"/><path class="sjgstzbof"/><path class="a8cyhwbdj"/><path class="j835zw5-z"/><path class="q7kpryb3v"/><path class="irrffbcbq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:calendar-today-duotone" /></template>
