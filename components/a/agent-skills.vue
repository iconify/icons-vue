<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eh-36tb7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="eh-36tb7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:agent-skills" /></template>
