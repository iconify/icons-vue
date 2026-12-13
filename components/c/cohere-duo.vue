<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mn71r0jcc.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/ma5v54b6u.css';
import '../../css/t/tj34gabzo.css';
import '../../css/p/pgq1odbko.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mn71r0jcc secondary"/><g class="dt0cm9dhy primary"><path class="ma5v54b6u"/><path class="tj34gabzo"/><path class="pgq1odbko"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:cohere-duo" /></template>
