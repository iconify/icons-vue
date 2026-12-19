<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y68mqtx-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y68mqtx-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-u-up-right" /></template>
