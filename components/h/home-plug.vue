<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e__2lqety.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e__2lqety"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-plug" /></template>
