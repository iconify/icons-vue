<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jbbs2dbql.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jbbs2dbql"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-dates-gloss" /></template>
