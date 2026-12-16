<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yr1npjb-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary yr1npjb-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:lunar-node-duotone" /></template>
