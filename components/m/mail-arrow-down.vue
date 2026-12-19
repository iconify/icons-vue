<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zvd25u2ea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zvd25u2ea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-arrow-down" /></template>
