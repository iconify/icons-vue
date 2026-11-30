<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y2r4vjbib.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y2r4vjbib"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="simple-icons:docker" /></template>
