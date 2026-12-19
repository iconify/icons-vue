<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gxe0s3ssd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gxe0s3ssd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-dollar" /></template>
