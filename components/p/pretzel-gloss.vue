<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g1atvob3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g1atvob3l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:pretzel-gloss" /></template>
