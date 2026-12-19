<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h18s8_r0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h18s8_r0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-synonyms" /></template>
