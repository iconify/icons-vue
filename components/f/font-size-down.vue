<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yhz0kgb0j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yhz0kgb0j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:font-size-down" /></template>
