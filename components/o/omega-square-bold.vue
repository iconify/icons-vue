<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lx2lldbrm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lx2lldbrm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:omega-square-bold" /></template>
