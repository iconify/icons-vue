<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/te0hbo6wl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="te0hbo6wl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:forward-square-bold" /></template>
