<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vkm2tobld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vkm2tobld"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:vm-image" /></template>
