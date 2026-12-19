<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ors0kpblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ors0kpblm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-up" /></template>
