<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vbrkd4bey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vbrkd4bey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-circle-horiz-line-half" /></template>
