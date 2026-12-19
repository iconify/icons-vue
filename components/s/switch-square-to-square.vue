<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sumjv6k2m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sumjv6k2m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:switch-square-to-square" /></template>
