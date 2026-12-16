<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/myo0c5ecm.css';
import '../../css/f/f-k5oeq-j.css';
import '../../css/r/r1w9tmb9q.css';
import '../../css/d/d5w1s-bdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="myo0c5ecm"/><path class="f-k5oeq-j wm-a"/><path class="r1w9tmb9q wm-s"/><path class="d5w1s-bdq wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:monitor-speaker" /></template>
