<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xo3t--9qf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xo3t--9qf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-in-center-right" /></template>
