<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uhv-vsbth.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uhv-vsbth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-arrow-down" /></template>
