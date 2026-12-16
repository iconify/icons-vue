<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b8pp2093p.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mv8q6-bkq.css';
import '../../css/r/ra6abwbbu.css';
import '../../css/u/uvbnmrzfm.css';
import '../../css/e/em55labkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b8pp2093p secondary"/><g class="dt0cm9dhy primary"><path class="mv8q6-bkq"/><path class="ra6abwbbu"/><path class="uvbnmrzfm"/><path class="em55labkz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:camera-check-duo" /></template>
