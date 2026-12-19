<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i7_tbsbsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i7_tbsbsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:workflow-square" /></template>
