<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mj8m5jkfb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mj8m5jkfb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:quatrefoil-straight-cross" /></template>
