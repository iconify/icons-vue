<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tppy-3ech.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tppy-3ech"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:trademark" /></template>
