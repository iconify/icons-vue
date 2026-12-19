<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qczlcrbcz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qczlcrbcz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-x-cw" /></template>
