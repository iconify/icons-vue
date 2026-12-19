<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w1u9_174d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w1u9_174d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-search" /></template>
