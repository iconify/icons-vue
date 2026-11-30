<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/shg8c67xf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="shg8c67xf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:poetry-logo" /></template>
