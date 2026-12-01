<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yyic7t1aa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yyic7t1aa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:select-filled" /></template>
