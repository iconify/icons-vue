<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pnd71l6wh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pnd71l6wh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-down" /></template>
