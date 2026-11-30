<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vi05_d4yr.css';
import '../../css/r/r2bwvtoqv.css';
import '../../css/n/n0ucn-0xs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vi05_d4yr"/><path class="r2bwvtoqv"/><path class="vi05_d4yr"/><path class="n0ucn-0xs"/><path class="r2bwvtoqv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:between-vertical-end-duotone" /></template>
