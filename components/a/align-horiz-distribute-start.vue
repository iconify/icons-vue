<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i-gf2xoob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i-gf2xoob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-horiz-distribute-start" /></template>
