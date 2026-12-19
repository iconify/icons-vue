<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l1384rbvj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l1384rbvj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-circle" /></template>
