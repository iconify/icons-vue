<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cbph7fbgb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cbph7fbgb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:network-traffic-up" /></template>
