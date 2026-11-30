<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ips9xfbbs.css';
import '../../css/v/vi05_d4yr.css';
import '../../css/j/jzhek-brp.css';
import '../../css/r/r2bwvtoqv.css';
import '../../css/n/n0ucn-0xs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ips9xfbbs"/><path class="vi05_d4yr"/><path class="jzhek-brp"/><path class="r2bwvtoqv"/><path class="n0ucn-0xs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:between-vertical-end-filled" /></template>
