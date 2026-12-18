<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p--z_ib9r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p--z_ib9r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:direction-down" /></template>
