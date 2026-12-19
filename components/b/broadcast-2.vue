<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dfbd2mnlb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dfbd2mnlb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:broadcast-2" /></template>
