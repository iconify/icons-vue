<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/el4b5vbel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="el4b5vbel"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-short-ellipse" /></template>
