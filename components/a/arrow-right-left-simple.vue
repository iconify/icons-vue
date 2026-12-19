<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvln24bcp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvln24bcp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-right-left-simple" /></template>
