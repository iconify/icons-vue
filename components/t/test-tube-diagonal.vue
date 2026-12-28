<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ulv7xbbdr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ulv7xbbdr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:test-tube-diagonal" /></template>
