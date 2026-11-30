<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kwah8vbrj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kwah8vbrj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:unlink-2" /></template>
