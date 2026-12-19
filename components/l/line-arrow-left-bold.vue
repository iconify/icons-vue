<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x-rsczfcn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x-rsczfcn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:line-arrow-left-bold" /></template>
