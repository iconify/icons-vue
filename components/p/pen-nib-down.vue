<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q9q2anbfb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="q9q2anbfb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pen-nib-down" /></template>
