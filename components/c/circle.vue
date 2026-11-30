<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qvc8wigdc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qvc8wigdc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:circle" /></template>
