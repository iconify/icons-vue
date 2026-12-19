<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uwx3pmbdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uwx3pmbdg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-right-left-simple" /></template>
