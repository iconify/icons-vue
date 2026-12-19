<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kt9w2ci5j.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fpy888b7f.css';
import '../../css/q/qjzyurbpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kt9w2ci5j secondary"/><g class="dt0cm9dhy primary"><path class="fpy888b7f"/><path class="qjzyurbpi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:sparkle-off-duo" /></template>
