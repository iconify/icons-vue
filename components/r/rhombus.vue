<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p99d9w_pq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p99d9w_pq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:rhombus" /></template>
