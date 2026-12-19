<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ow1dymmsg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ow1dymmsg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:menu-bold" /></template>
