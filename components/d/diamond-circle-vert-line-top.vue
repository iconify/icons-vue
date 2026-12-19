<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uu03g26rz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uu03g26rz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-circle-vert-line-top" /></template>
