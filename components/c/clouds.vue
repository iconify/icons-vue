<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kw_rjxbnf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kw_rjxbnf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clouds" /></template>
