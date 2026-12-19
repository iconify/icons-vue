<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-uutt3ev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-uutt3ev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-left" /></template>
