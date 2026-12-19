<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ynurmx5bf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ynurmx5bf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-reduce" /></template>
