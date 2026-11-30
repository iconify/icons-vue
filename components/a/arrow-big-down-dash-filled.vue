<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iaxpi7ctx.css';
import '../../css/r/r63eyfh3e.css';
import '../../css/h/hn573acsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="iaxpi7ctx"/><path class="r63eyfh3e"/><path class="hn573acsp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-big-down-dash-filled" /></template>
