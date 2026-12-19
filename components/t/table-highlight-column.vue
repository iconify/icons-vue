<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m0zp_ybvu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m0zp_ybvu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-highlight-column" /></template>
