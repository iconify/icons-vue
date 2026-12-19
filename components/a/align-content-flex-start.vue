<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jql7x0czr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jql7x0czr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-content-flex-start" /></template>
