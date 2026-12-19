<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dob3llzpc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dob3llzpc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-circles-ring" /></template>
