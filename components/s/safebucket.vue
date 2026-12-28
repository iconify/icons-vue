<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f0w4n8bjf.css';
import '../../css/i/i7jhbh_wb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="f0w4n8bjf"/><path class="i7jhbh_wb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:safebucket" /></template>
