<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p9f85bpst.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p9f85bpst"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-striped-simple" /></template>
