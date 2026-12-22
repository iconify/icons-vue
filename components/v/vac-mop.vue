<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yyb9mhbqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yyb9mhbqm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:vac-mop" /></template>
