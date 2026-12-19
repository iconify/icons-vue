<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pq025ebct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pq025ebct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-radius-bottom-right" /></template>
