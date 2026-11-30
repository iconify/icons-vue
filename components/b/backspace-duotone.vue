<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n_oazkbgu.css';
import '../../css/a/a0j7c0beb.css';
import '../../css/s/syu60vbzu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n_oazkbgu"/><path class="n_oazkbgu"/><path class="a0j7c0beb"/><path class="syu60vbzu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:backspace-duotone" /></template>
