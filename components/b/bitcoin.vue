<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yokg42lef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yokg42lef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:bitcoin" /></template>
