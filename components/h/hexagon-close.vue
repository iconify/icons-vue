<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-v7jg3bw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-v7jg3bw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-close" /></template>
