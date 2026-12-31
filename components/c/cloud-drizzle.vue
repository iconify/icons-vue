<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/shfd3_aos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="shfd3_aos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:cloud-drizzle" /></template>
