<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sxh27dvub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sxh27dvub"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:instagram" /></template>
