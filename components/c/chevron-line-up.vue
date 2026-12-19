<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sw4rtsbss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sw4rtsbss"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-line-up" /></template>
