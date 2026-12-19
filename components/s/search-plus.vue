<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l5gc40bbl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l5gc40bbl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-plus" /></template>
