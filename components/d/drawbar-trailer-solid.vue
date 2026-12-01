<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xjfy4mbxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xjfy4mbxp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:drawbar-trailer-solid" /></template>
