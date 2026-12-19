<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gxq1b86fn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gxq1b86fn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-inner" /></template>
