<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n22myzh_h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n22myzh_h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:surfboard-gloss" /></template>
