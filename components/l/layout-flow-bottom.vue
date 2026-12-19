<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oz4egsb9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oz4egsb9a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-flow-bottom" /></template>
