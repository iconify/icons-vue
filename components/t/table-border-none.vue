<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dg1vyli3z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dg1vyli3z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-border-none" /></template>
