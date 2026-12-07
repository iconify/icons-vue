<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m7jop9i9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m7jop9i9z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:arrows-from-axis-horizontal" /></template>
