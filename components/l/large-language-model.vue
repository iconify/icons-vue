<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c9x9l2bfr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c9x9l2bfr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:large-language-model" /></template>
