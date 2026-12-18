<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m3x22ph3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m3x22ph3h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:home" /></template>
