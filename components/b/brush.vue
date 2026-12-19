<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r2yyp8gto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r2yyp8gto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brush" /></template>
