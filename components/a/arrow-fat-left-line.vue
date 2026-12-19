<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d0h8lhbuh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d0h8lhbuh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-fat-left-line" /></template>
