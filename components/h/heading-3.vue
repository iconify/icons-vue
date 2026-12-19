<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dfnz-3bxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dfnz-3bxb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heading-3" /></template>
