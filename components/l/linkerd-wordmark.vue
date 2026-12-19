<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xyypmn2ju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="xyypmn2ju"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:linkerd-wordmark" /></template>
