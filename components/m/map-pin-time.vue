<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vm6vtpb4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vm6vtpb4i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-time" /></template>
