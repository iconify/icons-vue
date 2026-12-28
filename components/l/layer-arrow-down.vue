<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-un65bwt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-un65bwt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:layer-arrow-down" /></template>
