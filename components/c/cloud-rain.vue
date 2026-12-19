<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o2hj6vbuq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o2hj6vbuq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-rain" /></template>
