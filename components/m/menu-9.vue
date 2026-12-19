<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvgehwboi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gvgehwboi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-9" /></template>
