<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qsruocbmi.css';
import '../../css/c/c6lg_22eo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qsruocbmi"/><path class="c6lg_22eo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:tag-contrast" /></template>
