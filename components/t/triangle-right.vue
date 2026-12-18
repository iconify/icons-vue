<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cw6afcc2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cw6afcc2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:triangle-right" /></template>
