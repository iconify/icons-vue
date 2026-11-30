<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o1jatu8nv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o1jatu8nv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:bowling" /></template>
