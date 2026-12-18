<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/p/pp312-bfi.css';
import '../../css/r/ra4frgfvt.css';
import '../../css/f/fq6_n3b8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="pp312-bfi"/><path class="ra4frgfvt"/><path class="fq6_n3b8y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mail-ai" /></template>
