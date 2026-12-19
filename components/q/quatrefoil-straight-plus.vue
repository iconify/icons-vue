<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hl126f-1g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hl126f-1g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:quatrefoil-straight-plus" /></template>
