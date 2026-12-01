<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p_1melbga.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p_1melbga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:link" /></template>
