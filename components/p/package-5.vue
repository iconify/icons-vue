<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wndbt8bsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wndbt8bsp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:package-5" /></template>
