<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e3-zpjbve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e3-zpjbve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-graft" /></template>
