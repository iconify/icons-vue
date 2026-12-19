<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mdlbvybug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mdlbvybug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:snowflake-2" /></template>
