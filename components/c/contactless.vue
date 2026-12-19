<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mxryu6_hf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mxryu6_hf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:contactless" /></template>
