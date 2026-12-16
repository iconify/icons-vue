<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o16jq-ban.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jidgeobtp.css';
import '../../css/t/tooid_b9u.css';
import '../../css/s/s0s1d2b6q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o16jq-ban secondary"/><g class="dt0cm9dhy primary"><path class="jidgeobtp"/><path class="tooid_b9u"/><path class="s0s1d2b6q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:canvas-size-duo" /></template>
