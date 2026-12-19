<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lraa-9bvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lraa-9bvs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rotate-vert-ccw" /></template>
