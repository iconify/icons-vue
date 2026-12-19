<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fikc_shle.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fikc_shle"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-height-decrease" /></template>
