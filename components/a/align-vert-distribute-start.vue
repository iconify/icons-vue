<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/av1mecckt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="av1mecckt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-vert-distribute-start" /></template>
