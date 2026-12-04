<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m91-g6bvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m91-g6bvq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:echo" /></template>
