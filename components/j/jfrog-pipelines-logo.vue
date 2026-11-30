<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oo9_jrbym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oo9_jrbym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jfrog-pipelines-logo" /></template>
