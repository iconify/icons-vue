<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajb_sleao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ajb_sleao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:search-plus" /></template>
