<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rg-vh3abq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rg-vh3abq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:compass" /></template>
