<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ge6ni4bjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ge6ni4bjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:snowflake-3" /></template>
