<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oyp7-ackv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oyp7-ackv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-horiz" /></template>
