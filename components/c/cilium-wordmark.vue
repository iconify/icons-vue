<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vv6wqsf-v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="vv6wqsf-v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:cilium-wordmark" /></template>
