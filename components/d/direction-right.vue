<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h-5u9026m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-5u9026m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:direction-right" /></template>
