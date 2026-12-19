<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gaknwflog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gaknwflog"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pencil-simple-line" /></template>
