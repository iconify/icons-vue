<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gm0h198wh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gm0h198wh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone-rotate" /></template>
