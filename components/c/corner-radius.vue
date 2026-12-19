<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p7nv4sk7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p7nv4sk7d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:corner-radius" /></template>
