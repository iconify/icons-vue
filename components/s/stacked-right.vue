<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tfakbbcgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tfakbbcgq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-right" /></template>
