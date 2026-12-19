<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bplkmybvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bplkmybvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-arrows-line-vert" /></template>
