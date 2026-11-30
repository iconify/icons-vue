<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nxab-kxlu.css';
import '../../css/s/sh_0abcpm.css';
import '../../css/i/im__e2oek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nxab-kxlu"/><path class="sh_0abcpm"/><path class="im__e2oek"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-right-from-line" /></template>
