<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pg3rfl_6r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pg3rfl_6r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:function-play" /></template>
