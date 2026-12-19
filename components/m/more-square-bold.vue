<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oo5c5ynkx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oo5c5ynkx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:more-square-bold" /></template>
