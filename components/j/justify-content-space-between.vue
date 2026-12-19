<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wphur-10f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wphur-10f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:justify-content-space-between" /></template>
