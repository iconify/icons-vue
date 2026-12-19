<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m8w6eg8bx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m8w6eg8bx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:repeat-plus" /></template>
