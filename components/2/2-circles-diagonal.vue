<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pxnrkz-9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pxnrkz-9z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-circles-diagonal" /></template>
