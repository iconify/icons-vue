<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dabtsib2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dabtsib2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ikea-alpstuga-pm25" /></template>
