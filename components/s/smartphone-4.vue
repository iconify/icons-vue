<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nt00hbcyr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nt00hbcyr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone-4" /></template>
