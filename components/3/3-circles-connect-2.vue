<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tail43vjf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tail43vjf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-circles-connect-2" /></template>
