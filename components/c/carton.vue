<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fex0q3mwl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fex0q3mwl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:carton" /></template>
