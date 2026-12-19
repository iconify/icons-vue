<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q7cccqb3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q7cccqb3o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:maximize-3-bold" /></template>
