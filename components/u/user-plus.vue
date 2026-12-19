<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj26zn_hu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lj26zn_hu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-plus" /></template>
