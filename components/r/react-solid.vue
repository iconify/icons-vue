<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qkjp_vbts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qkjp_vbts"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:react-solid" /></template>
