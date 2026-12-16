<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zz86cdb5s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zz86cdb5s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-fold-gloss" /></template>
